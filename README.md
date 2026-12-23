# A 6,000-digit strobogrammatic emirp

**Jason Shweiri** · 23 December 2026 · [Full decimal expansion](record.md) · [Primality proof](proof.md)

Turn the prime **116911** upside down and it stays the same. Read it backwards and you get **119611**, a different prime. Here’s the same phenomenon with **6,000 digits**.

```math
\begin{aligned}
P &= 10^{5999} + m_P \cdot 10^{2936} + 1 \\
R &= 10^{5999} + m_R \cdot 10^{2936} + 1
\end{aligned}
```

Both numbers are **strobogrammatic** (unchanged by a half-turn) and **emirps** (primes that reverse to different primes).

The pair adds **1,000 digits** to [the previous pair in this repository](https://github.com/JShweiri/strobogrammatic-emirp/tree/7e22f5021a7306ea7751780437cfd6de3300437f). It exceeds [Arnav Garg’s 1,576-digit record](https://t5k.org/curios/page.php?curio_id=50818) by **4,424 digits**. *Prime Curios!* listed Garg’s pair as the largest known strobogrammatic emirps on 28 October 2026. The extra condition matters because [ordinary emirps can be much larger](https://primepuzzles.net/puzzles/puzz_020.htm).

## The symmetry is all in the middle

Both numbers begin and end with 1. Exactly 2,935 zeros separate each outer 1 from the 128-digit middle block. The block itself contains 110 zeros, leaving **20 nonzero digits** in the entire number.

| Operation on the middle block of $P$ | Result |
| --- | --- |
| Read left to right ($m_P$) | `60000000000000100000090000006000000100000010000009000000100000088000000100000060000001000000100000090000006000000100000000000009` |
| Read right to left ($m_R$) | `90000000000000100000060000009000000100000010000006000000100000088000000100000090000001000000100000060000009000000100000000000006` |
| Read right to left and swap 6 with 9 | `60000000000000100000090000006000000100000010000009000000100000088000000100000060000001000000100000090000006000000100000000000009` |

The last row describes a 180° rotation in a typeface where 0, 1 and 8 stay fixed. Reversal alone changes exactly eight positions.

## Verify both primes

This Python 3 script reconstructs both numbers, checks their symmetries and proves both prime. The witnesses for 2 and 5 are **3 and 2** for $P$ and **3 and 3** for $R$. Run it with assertions enabled. No packages are required.

```python
import sys
from math import gcd

if not __debug__:
    raise RuntimeError("Run Python with assertions enabled.")
if hasattr(sys, "get_int_max_str_digits") and 0 < sys.get_int_max_str_digits() < 6000:
    sys.set_int_max_str_digits(6000)

F, H = 10**2936, 10**127
swap = str.maketrans("69", "96")
block = "60000000000000100000090000006000000100000010000009000000100000088000000100000060000001000000100000090000006000000100000000000009"
blocks = (int(block), int(block[::-1]))
P, R = (H * F**2 + m * F + 1 for m in blocks)

assert P != R and str(P)[::-1] == str(R)
for name, n, m, a2, a5 in (("P", P, blocks[0], 3, 2), ("R", R, blocks[1], 3, 3)):
    digits = str(n)
    assert len(digits) == 6000 and digits.count("0") == 5980
    assert set(digits) <= set("01689")
    assert digits[::-1].translate(swap) == digits
    assert H + 1 < m < F
    assert (n - 1) % F == 0
    e = (n - 1) // 10
    u = pow(a2, e, n)
    v = u if a5 == a2 else pow(a5, e, n)
    assert pow(u, 5, n) == n - 1
    assert pow(v, 10, n) == 1 and gcd(v*v - 1, n) == 1
    print(name, "is prime.")
```

<details>
<summary><strong>Why the modular checks prove primality</strong></summary>

For either block $m$, write $N=HF^2+mF+1$, where $F=10^{2936}$ and $H=10^{127}$. The key inequality is $H+1<m<F$.

**Step 1. Every prime divisor is 1 modulo $F$.** For every prime $p$ dividing $N$, the check $u^5\equiv-1\pmod N$ forces the order of the first witness modulo $p$ to contain the full power of 2 in $N-1$. The checks $v^{10}\equiv1\pmod N$ and $\gcd(v^2-1,N)=1$ do the same for the power of 5 using the second witness. Both orders divide $p-1$, so $F$ divides $p-1$.

**Step 2. The middle block rules out a factorization.** Every positive divisor is a product of primes congruent to 1 modulo $F$. If $N$ were composite, we could write $N=(aF+1)(bF+1)$ for positive integers $a,b$. Expanding gives

```math
abF+a+b=HF+m.
```

Since $m<F$, we get $ab\le H$. Since $(a-1)(b-1)\ge0$, we also get

```math
a+b\le ab+1\le H+1<m<F.
```

Yet the expansion requires $a+b\equiv m\pmod F$. Two distinct integers between 0 and $F-1$ cannot be congruent modulo $F$. This rules out every composite factorization.

See the [full proof and an independent verifier](proof.md).

</details>

## How the search worked

The zeros are part of the proof. The pair was found at spacing 7, with a 128-digit middle block and $F=10^{2936}$.

1. Choose digits from 0, 1, 6, 8 and 9 for positions 1, 8, 15, …, 64 of the block. Rotation determines the ten mirrored digits. All other positions are zero.
2. Exclude the $3^{10}$ palindromes and count each reversal pair once. That leaves **4,853,288 pairs**.
3. Split the ten choices into two groups of five. For each sieve prime, match two lists of $5^5=3,125$ residues to find divisible candidates. Reject a pair if either member has a prime divisor at most 90,000,000.
4. Screen pairs from the **47,858 survivors** for probable primality in base 2. The CPU found the pair and certified both primes using the witnesses above.

---

[Related project · A 495,044-digit reversible semiprime](https://github.com/JShweiri/emirpimes)
