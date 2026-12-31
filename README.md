# Is the Fibonacci reverse-and-add palindrome sequence finite

## Original statement

Let $F(0)=0$, $F(1)=1$ and $F(k+2)=F(k+1)+F(k)$ for $k\ge0$. Write $R(x)$ for the integer obtained by reversing the decimal digits of $x$, discarding leading zeros and taking $R(0)=0$. Select a Fibonacci value $x=F(k)$ if $x+R(x)$ reads the same forwards and backwards in decimal. Count equal values only once.

Are there only finitely many such Fibonacci values?

## Source or original work

Vincenzo Librandi, OEIS A382082 revision 39, finiteness conjecture.

## Definitions and assumptions

Use nonnegative integer indices and ordinary decimal notation. Include zero and count the value one only once. Test the sum after exactly one addition.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Fibonacci numbers that give a palindrome after one reverse and add step

https://raw.githubusercontent.com/oeis/oeisdata/9b59c758280f870fb681f548fc4827e5ee2fc91c/seq/A382/A382082.seq

Paper 6b3696471f164a381c97929a / 3 / root

SHA-256: a296cd9b1c0e4060c30f78718a8f642718399a5320ce93bedf1e53385c60c9df

Vincenzo Librandi, OEIS A382082, revision thirty nine, lines four and five, selection rule and finiteness conjecture.

%N A382082 F(k) such that F(k) + (F(k) reversed) is a palindrome, where F(k) is a Fibonacci number.
%C A382082 Conjecture: The sequence appears to be finite.
