# A positive density of non-Wall–Sun–Sun primes

**Main result.** A positive lower density of primes \(p \equiv \pm 1 \pmod 5\) satisfy \(p^2 \nmid F_{p-1}\), where \(F_n\) is the \(n\)-th Fibonacci number. In particular, **there are infinitely many non-Wall–Sun–Sun primes** (non-Fibonacci–Wieferich primes), unconditionally.

- Paper (PDF): [`non_wall_sun_sun.pdf`](non_wall_sun_sun.pdf)
- LaTeX source: [`non_wall_sun_sun.tex`](non_wall_sun_sun.tex)

## Theorem

For all sufficiently large \(x\),

$$
\#\{\, p \le x : p \equiv \pm 1 \pmod 5,\ p^2 \nmid F_{p-1} \,\} \ \ge\ \frac{1}{1000}\,\frac{x}{\log x}.
$$

Equivalently, the Fibonacci quotient \(F_{p-1}/p\) is nonzero modulo \(p\) for a positive lower density of primes \(p \equiv \pm 1 \pmod 5\), and

$$
\sum_{k=1}^{p-1} \frac{\varphi^k}{k} \not\equiv 0 \pmod p, \qquad \varphi = \frac{1+\sqrt5}{2},
$$

for infinitely many primes \(p\).

A prime \(p > 5\) is a *Wall–Sun–Sun prime* (also called a *Fibonacci–Wieferich prime*) if \(p^2 \mid F_{p-(5/p)}\). No Wall–Sun–Sun prime is known. The question of whether infinitely many primes are *not* Wall–Sun–Sun primes was previously known only conditionally, under the abc conjecture.

## Abstract

We prove that a positive lower density of primes \(p\equiv\pm1\pmod5\) satisfy \(p^2\nmid F_{p-1}\). In particular, there are infinitely many non-Wall–Sun–Sun primes, and infinitely many primes \(p\equiv\pm1\pmod5\) for which \(\sum_{k=1}^{p-1}\varphi^k/k\not\equiv0\pmod p\). The proof constructs symmetric \(3m\times3m\) rational moment matrices from generating series of harmonic partial sums, establishes their nonvanishing modulo any Wall–Sun–Sun prime \(p=15m\pm1\) via a finite-difference zero lemma, and compares an analytic upper bound with \(p\)-adic rank bounds via the product formula.

## Method

The proof uses the determinant method of Matsusaka (arXiv:2611.36287), which Bachmann applied to prove that there are infinitely many non-Wieferich (base 2) and non-Wolstenholme primes. By Williams's congruence, the Fibonacci quotient corresponds to the level-5 interval harmonic sum \(\sum_{p/5<k<2p/5} 1/k \pmod p\) (a weight-1, level-5 finite multiple zeta value in Seki's framework).

## Keywords

Wall–Sun–Sun primes · Fibonacci–Wieferich primes · non-Wall–Sun–Sun primes · Fibonacci quotient · Fibonacci numbers modulo \(p^2\) · Wall's question · non-Wieferich primes · Fermat quotient of the golden ratio · Williams congruence · interval harmonic sums · finite multiple zeta values · Matsusaka determinant method · Lucas sequences

**MSC 2020:** Primary 11B39, 11A07; Secondary 11N13.

## AI disclosure

This paper was prepared with the assistance of the AI models Gemini 4 Neon, GPT-6.2 Sol, and Claude Opus 5.5.
