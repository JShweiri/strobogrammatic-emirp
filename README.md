# A 5,000-digit strobogrammatic emirp

**Jason Shweiri** · 22 December 2026 · [Full decimal expansion](https://github.com/JShweiri/strobogrammatic-emirp/blob/main/record.md)

Turn the prime **116911** upside down and it stays the same. Read it backwards and you get **119611**, a different prime. Here’s the same phenomenon with **5,000 digits**.

```math
\begin{aligned}
P &= 10^{4999} + 60060090060010090000010080088008001000006001009006009009 \cdot 10^{2472} + 1 \\
R &= 10^{4999} + 90090060090010060000010080088008001000009001006009006006 \cdot 10^{2472} + 1
\end{aligned}
```

Both numbers are **strobogrammatic** (unchanged by a half-turn) and **emirps** (primes that reverse to different primes).

At 5,000 digits, the pair exceeds [Arnav Garg’s 1,576-digit record](https://t5k.org/curios/page.php?curio_id=50818) by **3,424 digits**. *Prime Curios!* listed Garg’s pair as the largest known strobogrammatic emirps on 28 October 2026. The extra condition matters because [ordinary emirps can be much larger](https://primepuzzles.net/puzzles/puzz_020.htm).

## The symmetry is all in the middle

Both numbers begin and end with 1. Exactly 2,471 zeros separate each outer 1 from the 56-digit middle block. The block itself contains 38 zeros, leaving **20 nonzero digits** in the entire number.

| Operation on the middle block of $P$ | Result |
| --- | --- |
| Read left to right | `60060090060010090000010080088008001000006001009006009009` |
| Read right to left | `90090060090010060000010080088008001000009001006009006006` |
| Read right to left and swap 6 with 9 | `60060090060010090000010080088008001000006001009006009009` |

The last row describes a 180° rotation in a typeface where 0, 1 and 8 stay fixed. Reversal alone changes exactly ten positions.

## Verify both primes

This Python 3 script reconstructs both numbers, checks their symmetries and proves both prime using the same witness, **3**. Run it with assertions enabled. No packages are required.

```python
import sys
from math import gcd

if hasattr(sys, "get_int_max_str_digits") and 0 < sys.get_int_max_str_digits() < 5000:
    sys.set_int_max_str_digits(5000)

F, H = 10**2472, 10**55
swap = str.maketrans("69", "96")
blocks = (60060090060010090000010080088008001000006001009006009009, 90090060090010060000010080088008001000009001006009006006)
P, R = (H * F**2 + m * F + 1 for m in blocks)

assert P != R and str(P)[::-1] == str(R)
for n, m in zip((P, R), blocks):
    digits = str(n)
    assert len(digits) == 5000 and digits.count("0") == 4980
    assert set(digits) <= set("01689")
    assert digits[::-1].translate(swap) == digits
    assert H + 1 < m < F
    u = pow(3, (n - 1) // 10, n)
    assert pow(u, 5, n) == n - 1
    assert gcd(u*u - 1, n) == 1
    print("Proved prime for middle block", m)
```

<details>
<summary><strong>Why those two modular checks prove primality</strong></summary>

For either block $m$, write $N=HF^2+mF+1$, where $F=10^{2472}$ and $H=10^{55}$. The key inequality is $H+1<m<F$.

**Step 1. Every prime divisor is 1 modulo $F$.** Let $p$ be a prime divisor of $N$. The code computes $u=3^{(N-1)/10}$ modulo $N$. The first check gives $3^{(N-1)/2}\equiv-1\pmod p$. Squaring gives 1. Since $p$ is odd, the order of 3 modulo $p$ divides $N-1$ but cannot divide $(N-1)/2$.

The gcd check ensures $3^{(N-1)/5}\not\equiv1\pmod p$ for every such $p$. The order therefore contains the full powers of both 2 and 5 in $N-1$. In particular, $F$ divides the order, which in turn divides $p-1$. This is the order argument behind [Pocklington’s theorem](https://t5k.org/prove/prove3_1.html).

**Step 2. The middle block rules out a factorization.** Every positive divisor is a product of primes congruent to 1 modulo $F$. If $N$ were composite, we could write $N=(aF+1)(bF+1)$ for positive integers $a,b$. Expanding gives

```math
abF+a+b=HF+m.
```

Since $m<F$, we get $ab\le H$. Since $(a-1)(b-1)\ge0$, we also get

```math
a+b\le ab+1\le H+1<m<F.
```

Yet the expansion requires $a+b\equiv m\pmod F$. Two distinct integers between 0 and $F-1$ cannot be congruent modulo $F$. This rules out every composite factorization.

</details>

## How the search worked

The zeros are part of the proof. The pair was found at spacing 3, with a 56-digit middle block and $F=10^{2472}$.

1. Choose digits from 0, 1, 6, 8 and 9 for positions 1, 4, 7, …, 28 of the block. Rotation determines the ten mirrored digits. All other positions are zero.
2. Exclude the $3^{10}$ palindromes and count each reversal pair once. That leaves **4,853,288 pairs**.
3. Split the ten choices into two groups of five. For each sieve prime, match two lists of $5^5=3,125$ residues to find divisible candidates. Reject a pair if either member has a prime divisor at most 90,000,000.
4. Screen pairs from the **44,072 survivors** for probable primality in base 2. The base-3 proof above certifies the reported pair.

---

[Related project · A 495,044-digit reversible semiprime](https://github.com/JShweiri/emirpimes)
