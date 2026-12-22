# A 2,026-digit strobogrammatic emirp

**Jason Shweiri** · 22 December 2026 · [Full decimal expansion](https://github.com/JShweiri/strobogrammatic-emirp/blob/main/record.md)

Turn the prime **116911** upside down and it stays the same. Read it backwards and you get **119611**, a different prime. Here’s the same phenomenon with **2,026 digits**.

```math
\begin{aligned}
P &= 10^{2025} + 88616919600961691988 \cdot 10^{1003} + 1 \\
R &= 10^{2025} + 88919616900691961688 \cdot 10^{1003} + 1
\end{aligned}
```

Both numbers are **strobogrammatic** (unchanged by a half-turn) and **emirps** (primes that reverse to different primes).

At 2,026 digits, the pair exceeds [Arnav Garg’s 1,576-digit record](https://t5k.org/curios/page.php?curio_id=50818) by **450 digits**. *Prime Curios!* listed Garg’s pair as the largest known strobogrammatic emirps on 28 October 2026. The extra condition matters because [ordinary emirps can be much larger](https://primepuzzles.net/puzzles/puzz_020.htm).

## The symmetry is all in the middle

Both numbers begin and end with 1. Exactly 1,002 zeros separate each outer 1 from the 20-digit middle block. The block itself contains two zeros, leaving **20 nonzero digits** in the entire number.

| Operation on the middle block of $P$ | Result |
| --- | --- |
| Read left to right | `88616919600961691988` |
| Read right to left | `88919616900691961688` |
| Read right to left and swap 6 with 9 | `88616919600961691988` |

The last row describes a 180° rotation in a typeface where 0, 1 and 8 stay fixed. Reversal alone changes exactly ten positions.

## Verify both primes

This Python 3 script reconstructs both numbers, checks their symmetries and proves both prime using the same witness, **3**. Run it with assertions enabled. No packages are required.

```python
from math import gcd

F, H = 10**1003, 10**19
swap = str.maketrans("69", "96")
blocks = (88616919600961691988, 88919616900691961688)
P, R = (H * F**2 + m * F + 1 for m in blocks)

assert P != R and str(P)[::-1] == str(R)
for n, m in zip((P, R), blocks):
    digits = str(n)
    assert len(digits) == 2026 and digits.count("0") == 2006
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

For either block $m$, write $N=HF^2+mF+1$, where $F=10^{1003}$ and $H=10^{19}$. The key inequality is $H+1<m<F$.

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

The zeros are part of the proof. Varying only the middle block keeps the search small and makes both $P-1$ and $R-1$ divisible by $10^{1003}$. That large known factor makes the certificate possible.

1. Choose the first ten digits of the block from 0, 1, 6, 8 and 9. Rotation determines the other ten.
2. Exclude the $3^{10}$ palindromes and count each reversal pair once. That leaves **4,853,288 pairs**.
3. Split the ten choices into two groups of five. For each sieve prime, match two lists of $5^5=3,125$ residues to find divisible candidates. Reject a pair if either member has a prime divisor at most 80,000,000.
4. Test the **48,270 surviving pairs** for probable primality in base 2. Apply the base-3 proof above to the pair that passed.

---

[Related project · A 495,044-digit reversible semiprime](https://github.com/JShweiri/emirpimes)
