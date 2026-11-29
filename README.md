# CD-assignment-ishika
# Compiler Design – Parsing Techniques

## 📚 Overview
This repository contains implementations of different parsing techniques used in Compiler Design. These techniques are used during the syntax analysis phase of a compiler to check whether an input string follows the grammar rules.

## 📌 List of Parsing Techniques

### 1. Recursive Descent Parser
- A top-down parsing technique.
- Uses a set of recursive procedures to parse the input string.
- Each non-terminal in the grammar is represented by a function.
- It attempts to match the input with the grammar productions.

### 2. Predictive Parser (LL Parser)
- A top-down parsing technique.
- Parses input from Left to Right.
- Produces a Leftmost derivation.
- Uses a parsing table to decide which production to apply.
- Does not require backtracking.

### 3. Backtracking Parser
- A top-down parsing technique.
- Tries different grammar productions to find a valid parse.
- If one production fails, it goes back and tries another production.
- Useful for understanding parsing when multiple choices are available.

### 4. Shift-Reduce Parser
- A bottom-up parsing technique.
- Uses a stack to perform parsing operations.
- Performs two main operations:
  - **Shift:** Moves the next input symbol onto the stack.
  - **Reduce:** Replaces a sequence of symbols with a non-terminal.
- Also uses Accept and Error operations.

### 5. Operator Precedence Parser
- A bottom-up parsing technique.
- Uses precedence relations between operators.
- Determines whether to shift or reduce based on operator precedence.
- Commonly used for parsing arithmetic expressions.

### 6. SLR Parser (Simple LR Parser)
- A bottom-up parsing technique.
- Uses LR(0) items and FOLLOW sets.
- Constructs ACTION and GOTO parsing tables.
- It is simpler to implement than CLR and LALR parsers.

### 7. CLR Parser (Canonical LR Parser)
- A bottom-up parsing technique.
- Uses LR(1) items with lookahead symbols.
- Provides powerful parsing capabilities.
- Generates more states than SLR and LALR parsers.

### 8. LALR Parser (Look-Ahead LR Parser)
- A bottom-up parsing technique.
- Combines LR(1) states having the same LR(0) core.
- Produces smaller parsing tables than CLR.
- Commonly used in practical compiler construction.

## 🔍 Classification of Parsing Techniques

| Top-Down Parsing | Bottom-Up Parsing |
|---|---|
| Recursive Descent | Shift-Reduce |
| Predictive (LL) | Operator Precedence |
| Backtracking | SLR |
| | CLR |
| | LALR |

## 🎯 Objective
The main objective of this repository is to understand and implement different parsing techniques used in Compiler Design and learn how a compiler performs syntax analysis.

## 🛠️ Technologies Used
- Programming Language: C / C++ / Python (depending on implementation)
- Concepts: Compiler Design and Syntax Analysis
- Platform: VS Code / GCC / Python

## 📖 Conclusion
Parsing is an important phase of compiler design. Different parsing techniques provide different approaches to analyzing input strings according to grammar rules. Understanding these techniques helps in learning how compilers check the syntactic correctness of source code.

---
**Subject:** Compiler Design  
**Topic:** Syntax Analysis – Parsing Techniques
