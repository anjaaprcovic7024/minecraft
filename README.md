# Minecraft-themed programming language and compiler (Java)

A small statically typed programming language whose keywords come from Minecraft, and a compiler for it written from scratch in Java: lexer, parser, semantic analysis and intermediate code generation, with no parser generators.

Built by Anja Aprcović and Luka Stoiljković for the Compilers course (Programski prevodioci) at the School of Computing (RAF), Belgrade, 2025/26.

## Example

```text
mine gold add(gold a, gold b) {
    loot a + b:
}

mine gold main() {
    gold x#5:
    chain s#"Steve":
    gold sum#add(x, 10):

    dig (x > 3) {
        collect(s):
    } deeper (sum < 5) {
        collect(sum):
    } bedrock {
        collect("nothing"):
    }

    chest[gold] arr#[1, 2, 3]:
    arr[0]#10:

    loot 0:
}
```

## The language

| Concept | Keyword | | Type | Keyword |
| --- | --- | --- | --- | --- |
| function | `mine` | | int | `gold` |
| return | `loot` | | double | `diamond` |
| if / else if / else | `dig` / `deeper` / `bedrock` | | long | `emerald` |
| for loop | `craft` | | char | `iron` |
| while / do-while | `build` / `do ... build` | | string | `chain` |
| print / read | `collect` / `drop` | | boolean | `redstone` (`powered` / `unpowered`) |
| class, inheritance | `fortress`, `extends` | | array | `chest[T]` |

Assignment is `#` and statements end with `:`. The language also supports global variables, nested scopes, casts, the ternary operator, bitwise and logical operators. The full grammar is in [`src/main/grammar/formal_grammar`](src/main/grammar/formal_grammar).

## Compiler pipeline

1. **Lexical analysis** (`lexer/`): turns source code into tokens and reports lexical errors with their position.
2. **Parsing** (`parser/`): a hand-written parser that follows the formal grammar, builds an abstract syntax tree and exports it as JSON (`program_parsed.json`).
3. **Semantic analysis** (`semantic/`): symbol table with scopes, type checking, function call checks, a required `main` returning `gold`, and errors such as undefined or redeclared variables and missing returns. Produces a typed AST (`program_typed.json`).
4. **Intermediate code generation** (`intermidiate/`): generates intermediate code from the typed AST (`program_generated.txt`).

## Test programs

`src/main/resources` contains valid programs (`zadatak*.bg`) and programs that must fail with a lexical, syntax or semantic error (`greska_lex*`, `greska_syn*`, `greska_sem*`).

## Running

Requires Java 21 and Maven.

```bash
mvn compile
cd src/main/resources
java -cp "../../../target/classes:<path to jackson-databind and its dependencies>" main.Application zadatak2.bg
```

The easiest way is to open the project in IntelliJ IDEA, set the working directory of the run configuration to `src/main/resources` and pass the file name (for example `zadatak2.bg`) as the program argument.

