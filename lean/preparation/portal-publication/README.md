# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Row-deletion outputs never contain 1, so Φ is not surjective

## Original statement

    Setup: a numerical set is a cofinite $U\subseteq\mathbb N_0$ with $0\in U$; it is proper if $U\ne\mathbb N_0$, with gaps $G(U)=\mathbb N_0\setminus U$, Frobenius number $F(U)=\max G(U)$ and genus $g(U)=|G(U)|$. A numerical semigroup is a numerical set closed under addition; $PF(S)=\{f\in G(S): f+s\in S\ \forall s\in S\setminus\{0\}\}$, $t(S)=|PF(S)|$, and $S$ is almost symmetric if it is proper with $2g(S)=F(S)+t(S)$. A proper numerical set $U$ is symmetric if for every $0\le a\le F(U)$ exactly one of $a$, $F(U)-a$ lies in $U$. The row-deletion map $\Phi$ is: $D(S)=PF(S)\setminus\{F(S)\}$ and $G(\Phi(S))=\{r-|\{d\in D(S):d<r\}| : r\in G(S)\setminus D(S)\}$, used for every proper numerical semigroup $S$. Statement: (i) for every proper numerical semigroup $S$, $1\notin\Phi(S)$. (ii) Consequently, not every symmetric numerical set $T$ equals $\Phi(S)$ for some proper almost symmetric numerical semigroup $S$.

## Source or original work

    The cited manuscript, version 5.

## Definitions and assumptions

    (i) S is a proper numerical semigroup (almost symmetry is not needed). (ii) None.
