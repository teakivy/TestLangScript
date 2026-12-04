<h1 align="center">TestLangScript</h1>

<p align="center">
  <strong>An experimental programming language that compiles to JavaScript.</strong>
</p>

<p align="center">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&amp;logo=javascript&amp;logoColor=black">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white">
  <img alt="Nearley" src="https://img.shields.io/badge/Parser-Nearley-555555?style=flat-square">
  <img alt="Version 0.0.1" src="https://img.shields.io/badge/Version-0.0.1-blue?style=flat-square">
</p>

TestLangScript (TLS) is a small programming language I created in 2021 to explore how programming languages are parsed and compiled. It uses a custom syntax with variables, functions, arrays, and control flow, and generates executable JavaScript rather than implementing its own virtual machine.

The project is built in Node.js using [Moo](https://github.com/no-context/moo) for lexical analysis and [Nearley](https://nearley.js.org/) for parsing. The JavaScript code generator and runtime translate the resulting abstract syntax tree into a program that can be run with Node.js.

## ✨ Features

- Custom `.tls` source files and grammar.
- Mutable variables, constants, arrays, and expressions.
- Conditional statements, while loops, and three forms of for loops.
- Named functions, anonymous functions, and explicit return statements.
- JSON abstract syntax tree (AST) generation.
- JavaScript code generation with a small built-in runtime.
- A command-line runner that combines parsing, generation, and execution.

## 📦 Getting Started

### Requirements

- Node.js (tested with Node.js 22.16.0).
- npm for installing dependencies.

```bash
git clone https://github.com/teakivy/TestLangScript.git
cd TestLangScript
npm install
```

The repository includes a sample program in [`main.tls`](main.tls) that demonstrates Fibonacci numbers, arrays, functions, and loops. Run it with:

```bash
node run.js main.tls
```

The runner creates `main.ast` and regenerates `main.js` before executing the generated JavaScript. Some output varies because the sample uses random integers.

### Hello, World!

Create a file named `hello.tls` in the project directory:

```text
print("Hello, World!");
```

Run it:

```bash
node run.js hello.tls
```

Output:

```text
Hello, World!
```

Use `.tls` filenames without spaces and run the commands from the repository root. The runner writes `.ast` and `.js` files beside the input file, overwriting existing files with those names.

## 💻 Language Reference

TLS uses semicolon-terminated statements and brace-delimited blocks. Separate statements with newlines. Comments begin with `//`.

### Variables and expressions

Use `let` to declare a mutable variable and `const` for a constant. Variables can be reassigned or updated using compound assignment and increment/decrement operators.

```text
let count = 0;
const message = "Hello, TLS!";
print(message);
count += 2;
count++;
print(count);
```

The language supports integer and double-quoted string literals, identifiers, and arrays. Operators are translated to JavaScript:

| Category | Operators |
| --- | --- |
| Arithmetic | `+`, `-`, `*`, `/`, `%` |
| Comparison | `==`, `!=`, `<`, `>`, `<=`, `>=` |
| Logical | `&&`, `\|\|` |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=` |
| Increment / decrement | `++`, `--` |

`==` generates JavaScript's strict equality operator (`===`), while `!=` generates `!=`. Mutable declarations generate JavaScript `var`, not `let`.

### Arrays

Arrays use square brackets and zero-based indexing. Individual elements can be read or reassigned.

```text
let values = [10, 20, 30];
values[1] = 25;
print(values[1]);
```

Output: `25`

### Conditionals

```text
let count = 3;
if (count == 3) {
    print("Three");
} else {
    print("Other");
};
```

The `else` block is optional. Note the semicolon after the closing brace.

### Loops

A `while` loop repeats while its condition is true:

```text
let count = 0;
while (count < 3) {
    print(count);
    count++;
};
```

TLS also supports three forms of `for` loops:

**Traditional for loop**

```text
for (let i = 0; i < 3; i++;) {
    print(i);
};
```

**Repeat a fixed number of times**

```text
for (3;) {
    print("Hi");
};
```

**Iterate through an array or range**

```text
for (n in range(1, 6);;) {
    print(n);
};
```

Use `break;` to exit a loop early. Fixed-count loops generate a JavaScript loop with a local counter named `i`.

### Functions and lambdas

Declare a named function using `func`:

```text
func square(n) {
    return n * n;
};

print(square(5););
```

Anonymous functions use the `->` operator:

```text
let double = (n) -> {
    return n * 2;
};

let result = double(4);;
print(result);
```

Function calls include their own terminating semicolon, even when used inside another expression. This is why nested calls such as `print(square(5););` and assignments such as `let result = double(4);;` contain an extra semicolon. This is part of the current grammar, not a typo.

### Built-in Functions

| Function | Description | Example |
| --- | --- | --- |
| `print(...)` | Writes one or more values to the console. | `print("Hello", 123);` |
| `randInt(min, max)` | Returns a random integer between the two bounds, inclusive. | `let roll = randInt(1, 6);;` |
| `range(end)` | Returns integers from zero up to, but not including, `end`. | `print(range(5););` |
| `range(start, end)` | Returns integers from `start` up to, but not including, `end`. | `print(range(2, 5););` |

## 📝 Example Program

The following program prints the squares of the numbers 1 through 5:

```text
func square(n) {
    return n * n;
};

for (n in range(1, 6);;) {
    print(square(n););
};
```

Save it as `example.tls` and run `node run.js example.tls`.

Output:

```text
1
4
9
16
25
```

The generated JavaScript (excluding the appended runtime helpers) is:

```javascript
function square(n) {
    return n * n;
}
for (const n of range(1, 6)) {
    $print(square(n))
}
```

## 🛠️ How It Works

```text
TLS source (.tls)
    |
    v
Moo lexer -> Nearley parser
    |
    v
Abstract syntax tree (.ast / JSON)
    |
    v
JavaScript generator + runtime
    |
    v
Generated JavaScript (.js)
    |
    v
Node.js execution
```

1. **Lexing:** Moo converts source text into tokens such as identifiers, numbers, strings, and operators.
2. **Parsing:** Nearley matches tokens against the custom grammar and produces an AST representing the program's structure.
3. **Code generation:** A recursive generator translates AST nodes into JavaScript statements and expressions, then appends the runtime functions.
4. **Execution:** Node.js runs the generated JavaScript directly.

The stages can also be run separately to inspect the compiler output:

```bash
node parse.js example.tls
node generate.js example.ast
node example.js
```

### Project Structure

| File | Purpose |
| --- | --- |
| [`lexer.js`](lexer.js) | Token definitions for the Moo lexer. |
| [`test.ne`](test.ne) | Nearley grammar and AST construction rules. |
| [`testLangScript.js`](testLangScript.js) | Compiled Nearley grammar. |
| [`parse.js`](parse.js) | Parses a TLS file and writes its AST as JSON. |
| [`generate.js`](generate.js) | Translates AST nodes into JavaScript. |
| [`runtime.js`](runtime.js) | Built-in functions appended to generated code. |
| [`run.js`](run.js) | Runs the complete compilation and execution pipeline. |
| [`main.tls`](main.tls) | Example TLS program. |
| [`main.ast`](main.ast) | Generated AST for the example program. |
| [`main.js`](main.js) | Generated JavaScript for the example program. |

### Modifying the grammar

After editing `test.ne`, regenerate the compiled grammar used by `parse.js`:

```bash
npx nearleyc test.ne -o testLangScript.js
```

Then run a `.tls` program as usual. The existing `npm run parse` script writes to `test.js` instead, so use the command above to update the parser that the runner actually loads.

## 📌 Project Status

TestLangScript is a personal experimental project, not a production-ready language. The implementation intentionally remains small and has some limitations:

- The parser accepts the first result when the grammar is ambiguous. Expression precedence and grouping are not fully modeled by the grammar.
- Decimal literals, standalone boolean literals, and general unary expressions are not reliably supported.
- Lambda blocks require explicit `return` statements to return a value.
- Error reporting and validation are minimal. Use a new filename when experimenting to avoid accidentally running stale generated files after a failed parse.
- Generated programs execute as ordinary Node.js code; TLS is not a sandbox for untrusted scripts.

## 📄 Credits

Developed by [TeakIvy](https://github.com/teakivy) in 2021.

The project uses Moo, Nearley, and mz.
