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
