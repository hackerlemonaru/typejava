# The TypeJava Guide

This guide teaches the TypeJava language. It assumes you have written some TypeScript or another
C-like typed language, so it focuses on what TypeJava supports and where it deliberately differs.

TypeJava is not JavaScript and is not a TypeScript implementation. It compiles a single source file
to JVM bytecode. There is no browser runtime, module loader, `undefined`, or prototype chain.

## A complete program

Here is a small but complete TypeJava program. It declares nominal object types, uses a nullable
number and `TjArray`, implements an object method with `this`, mutates program state in a `while`
loop, and builds a result:

```ts
type Item = {
  readonly name: string;
  readonly quantity: number | null;
};

type Report = {
  total: number;
  missing: TjArray<string>;
};

type Builder = {
  build: (this: Builder, items: TjArray<Item>) => Report;
};

const builder: Builder = {
  build(this: Builder, items: TjArray<Item>): Report {
    const report: Report = {
      total: 0,
      missing: TjArray.create()
    };

    let i: number = 0;
    while (i < items.size()) {
      const item: Item = items.get(i);

      if (item.quantity == null) {
        report.missing.add(item.name);
      } else {
        report.total = report.total + item.quantity;
      }

      i = i + 1;
    }

    return report;
  }
};

const items: TjArray<Item> = TjArray.create();
items.add({ name: "bolts", quantity: 12 });
items.add({ name: "nuts", quantity: null });

const report: Report = builder.build(items);
console.log("total:", report.total);
console.log("missing:", report.missing.size());
```

The rest of this guide explains the pieces used above, then calls out the semantic differences from
TypeScript.

## A program is a single file

A TypeJava program contains top-level declarations and statements:

```ts
type Message = {
  readonly text: string;
};

const message: Message = { text: "hello" };

function render(value: Message): string {
  return "[" + value.text + "]";
};

console.log(render(message));
```

All type declarations, functions, variables, and executable statements live in one file. There are
no imports or language modules; a program has a single compilation unit. The `export` keyword
exists only to expose a function to the Java host; see the
[implementor guide](IMPLEMENTATORS_GUIDE.md).

Executable top-level statements run when the program is instantiated or run. Compilation is
fail-fast: the first lexical, syntax, or type error stops compilation.

## Lexical basics

- Comments use `//` for one line and `/* ... */` for blocks.
- Strings use double quotes only. Single quotes and backticks are errors. The usual escapes such as
  `\"`, `\\`, `\n`, `\t`, and `\u0041` are supported.
- Numbers are written as digits with an optional decimal part, for example `42` or `12.5`. They are
  always represented as JVM `double`; there is no separate integer type. Hex literals, exponents,
  and numeric separators are not supported.
- `true`, `false`, and `null` are literals.
- Statements and declarations end with semicolons. This is not optional. Control-flow blocks do not
  take a semicolon after the closing brace, but function declarations and type aliases do.

## Types

The primitive types are `number`, `string`, `boolean`, and `void`. `void` is a return type, not a
storable value type. `null` is a literal and a type only in the nullable form described below.

Every variable, parameter, and return type is written explicitly. Type annotations and type
arguments are never inferred except for native factory calls such as `TjArray.create()`, which
require a contextual type.

### Type aliases

`type` gives a name to another type:

```ts
type UserId = string;
type MaybeName = string | null;
type Scores = TjMap<string, number>;
```

Aliases can be generic:

```ts
type Box<T> = {
  value: T;
};

type Registry<T> = TjMap<string, TjArray<T>>;
```

Generic parameters are allowed on type declarations only. Functions and methods cannot declare
their own type parameters. Type arguments must be written explicitly at each use; there is no
generic function inference.

### Object types are nominal

An object type declares fields and, optionally, function-typed fields:

```ts
type User = {
  name: string;
  score: number | null;
};

type Scoreboard = {
  summarize: (this: Scoreboard, user: User) => string;
};
```

Object types are nominal. Two separately declared types with identical fields are not
interchangeable, unlike TypeScript's structural typing:

```ts
type Left = { value: number; };
type Right = { value: number; };

const left: Left = { value: 1 };
const right: Right = left; // error: Left is not Right
```

An object literal must have a contextual nominal object type, usually from a variable annotation,
parameter, field, or return position. Every field must be provided, and unknown fields are errors.

An alias that resolves to an object type creates a nominal type. Aliases that resolve to primitives,
collections, nullable types, or other non-object types are transparent aliases.

Inline object types are allowed where a type is expected:

```ts
function xOf(point: { x: number; }): number {
  return point.x;
};

console.log(xOf({ x: 4 }));
```

The inline shape is still resolved as a nominal type internally.

### Readonly fields

Fields can be marked `readonly`:

```ts
type Point = {
  readonly id: string;
  x: number;
  y: number;
};
```

`readonly` is checked at compile time. It prevents assigning to that field, but it does not freeze
the object and is not deep. A `readonly` field can still reference a mutable object. As with
TypeScript, `readonly` is shallow.

### Nullability

The only union form is nullable: `T | null`. There is no `undefined`, optional-property syntax,
general union, or intersection type.

```ts
type Log = {
  readonly level: number | null;
  readonly message: string;
};
```

You must check for null before using a nullable value:

```ts
function describe(level: number | null): string {
  if (level == null) {
    return "unknown";
  }

  return "level " + level;
};
```

The checker narrows `T | null` to `T` inside `if (value != null)` and after an early
`if (value == null) { return ...; }`. The same narrowing works for fields. Narrowing is forgotten
after an assignment, and field narrowing is forgotten after calls that could mutate the object.

Use `== null` and `!= null`. There is no optional chaining (`?.`), nullish coalescing (`??`), or
non-null assertion (`!`) operator. The `!` operator is boolean negation only.

### Function types

Function types may be used only as the type of an object field, directly or through an alias. They
use arrow syntax and may declare a `this` parameter first:

```ts
type Counter = {
  value: number;
  increment: (this: Counter) => number;
};

type Adder = {
  add: (left: number, right: number) => number;
};
```

Parameter names in a function type are documentation; implementations choose their own names. If
the function type declares `this: SomeType`, the implementation must declare a matching `this`
parameter first.

Functions are not first-class values. You cannot store a function in a variable, pass it as an
argument, or return it. Function types describe object methods that are called directly.

## Variables and scope

Declare variables with `let` or `const`. Both require an explicit type and an initializer:

```ts
let total: number = 0;
const label: string = "total";

total = total + 1;
label = "other"; // error: cannot assign to constant
