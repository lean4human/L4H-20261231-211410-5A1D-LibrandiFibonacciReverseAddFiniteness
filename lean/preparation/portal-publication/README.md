# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Is the Fibonacci reverse-and-add palindrome sequence finite

## Original statement

    Let $F(0)=0$, $F(1)=1$ and $F(k+2)=F(k+1)+F(k)$ for $k\ge0$. Write $R(x)$ for the integer obtained by reversing the decimal digits of $x$, discarding leading zeros and taking $R(0)=0$. Select a Fibonacci value $x=F(k)$ if $x+R(x)$ reads the same forwards and backwards in decimal. Count equal values only once.
    
    Are there only finitely many such Fibonacci values?

## Source or original work

    Vincenzo Librandi, OEIS A382082 revision 39, finiteness conjecture.

## Definitions and assumptions

    Use nonnegative integer indices and ordinary decimal notation. Include zero and count the value one only once. Test the sum after exactly one addition.
