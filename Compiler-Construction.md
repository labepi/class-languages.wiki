# Introduction

O processo de construção de compiladores envolve a criação de um _software_, denominado _parser_, capaz de reconhecer e analisar um programa escrito na linguagem definida por uma gramática.

Dado um programa escrito na linaguem definida, o _parser_ deve ser capaz de construir uma estrutura de dados, normalmente uma árvore sintática ou alguma outra estrutura hirárquica, enquanto verifica se a sintáxe do programa está correta.
Eles podem ser definidos em dois grupos:

  * Top down: ;
  * Bottom up: .

Classificação dos tipos clássicos de parsers.

```mermaid
flowchart LR
    parser --> top-down
    parser --> bottom-up

    top-down --> RD
    top-down --> LL1["LL(1)"]

    bottom-up --> LR
    bottom-up --> OP

    LR --> LR0["LR(0)"]
    LR --> SLR1["SLR(1)"]
    LR --> LALR1["LALR(1)"]
    LR --> CLR1["CLR(1)"]
```

## Hand-written

## Tools