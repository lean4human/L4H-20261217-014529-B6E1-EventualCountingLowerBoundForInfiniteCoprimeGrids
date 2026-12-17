# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    An eventual counting lower bound for infinite coprime grids

## Original statement

    Prove that there exist infinite sets $A,B$ of positive integers forming a coprime grid, a real constant $c>0$, and a real threshold $X>e$ such that for every real $x\ge X$, $S_{A,B}(x)\ge c\left(\frac{\log x}{\log\log x}\right)^2$.

## Source or original work

    Sungchul Lee, On the Density of Pairwise Coprime Sumsets, 23 June 2026 manuscript. Theorem 1.2, p. 2. A quantitative result for Straus’s question, Erdős Problem 432.

## Definitions and assumptions

    For sets $A$ and $B$ of positive integers, let $A+B=\{a+b:a\in A,\ b\in B\}$ and $S_{A,B}(x)=|(A+B)\cap[1,x]|$ for real $x\ge 1$. Each sum value is counted once. Call $(A,B)$ a coprime grid if for all $a,a'\in A$ and $b,b'\in B$ with $(a,b)\ne(a',b')$, one has $\gcd(a+b,a'+b')=1$. Since every sum is at least two, the addition map on $A\times B$ is injective. The logarithms are natural.
