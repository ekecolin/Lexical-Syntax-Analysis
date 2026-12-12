# CCAL Compiler Front End: Lexer, Parser and Semantic Analysis

A compiler front end for **CCAL**, a small programming language, built in Java with **ANTLR 4**. Built for the Compiler Construction module at Dublin City University.

## What it does

### Assignment 1: Lexical and syntax analysis
- Defines CCAL's full grammar in [`CCAL.g4`](assignment1/CCAL.g4).
- ANTLR generates a **lexer** (which splits code into tokens) and a **parser** (which checks the code follows the grammar).
- Given a `.ccl` file, the program reports either `file.ccl parsed successfully` or `file.ccl has not parsed`.

### Assignment 2: Semantic analysis and intermediate code
- **Symbol table** with scoping, tracking every variable, constant and function.
- **Semantic checks** that catch errors a parser can't, such as variables defined twice, `void` variables and misuse of constants ([`EvalVisitor.java`](assignment2/EvalVisitor.java)).
- **Intermediate code generation:** walks the parse tree to produce intermediate code with labels and jumps ([`IrVisitor.java`](assignment2/IrVisitor.java)).

## Running it

```bash
cd assignment1            # or assignment2
javac CCAL*.java
java CCAL file.ccl
```

The ANTLR 4.7.2 library is included in [`lib/`](lib).

## Tools

Java · ANTLR 4 · visitor and listener patterns


## Author

Built by **Colin Ekedigwe**: [LinkedIn](https://linkedin.com/in/colin-ekedigwe) · [GitHub](https://github.com/ekecolin)
