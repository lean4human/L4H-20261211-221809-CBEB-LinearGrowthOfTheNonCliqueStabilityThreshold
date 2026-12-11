# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does the non-clique stability threshold grow linearly?

## Original statement

    Does $q^*(n)=\Theta(n)$ for the threshold defined below? That is, do there exist two real constants $c,C>0$ and an integer $n_0\ge 0$ such that every integer $n\ge n_0$ satisfies
    
    $$
    c n\le q^*(n)\le C n?
    $$
    
    Liu cites Geneson’s linear upper bound $q^*(n)\le n-2$ for sufficiently large $n$. The remaining bound is $q^*(n)\ge c n$ for a single $c>0$ at every sufficiently large size.

## Source or original work

    Weida Liu posed the linear-growth question in the final sentence of the opening paragraph of Section Five on page eleven of the second version of Unbounded Parameter Thresholds for Non-Clique Stable Fixed Points in Combinatorial Threshold-Linear Networks.

## Definitions and assumptions

    For a nonnegative integer $n$, write $[n]=\{1,\ldots,n\}$. Consider loopless directed graphs on $[n]$. A graph is non-clique if some ordered pair of distinct vertices is missing its arc. Its non-edge matrix $N$ has zero diagonal and, for $i\ne j$, has $N_{ij}=1$ if the arc from $j$ to $i$ is absent and $N_{ij}=0$ otherwise.
    
    Use legal real parameters $\varepsilon,\delta>0$ satisfying $\varepsilon<\delta/(1+\delta)$. Their inhibition ratio is $q=\delta(1-\varepsilon)/\varepsilon>1$. At uniform input one, let $I_n$ be the identity, let $J_n$ be the all-ones matrix, and set
    
    $$
    A=I_n-W=\varepsilon I_n+(1-\varepsilon)J_n+(\delta+\varepsilon)N,
    $$
    
    where $W$ is the network weight matrix. A linearly stable full-support fixed point is a vector $x\in\mathbb R^n$ with every $x_i>0$ and $Ax=\mathbf 1$, such that every complex eigenvalue of $A$ has strictly positive real part. The network is nondegenerate if, for every nonempty $\rho\subseteq[n]$, the principal submatrix $A_\rho$ is nonsingular and, for every column index $i\in\rho$, replacing column $i$ of $A_\rho$ by the all-ones vector also yields a nonsingular matrix.
    
    Let $S_n$ consist of the real ratios $q>1$ for which some nondegenerate non-clique network on exactly $n$ vertices, at some legal parameters of ratio exactly $q$, admits such a fixed point. Set $q^*(n)=\sup S_n$ when $S_n\ne\varnothing$, and $q^*(n)=1$ when $S_n=\varnothing$.
