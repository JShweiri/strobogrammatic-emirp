# How the strobogrammatic emirp search works

A **strobogrammatic emirp** is a prime that looks the same after a 180° turn and becomes a **different prime** when read backwards.

The program builds the symmetry into every candidate. It then looks for the cheapest way to reject a pair. A small divisor of either number is enough. Only pairs that survive every screen reach the primality proof.

## 1. Build the pair

1. Choose a target digit length. Put a `1` at each end and fill the space between them with zeros.
2. Select positions on one side of the center. Try every combination of `0`, `1`, `6`, `8` and `9` in those positions.
3. Fill the matching positions across the center using the rotation rules. A half-turn leaves `0`, `1` and `8` unchanged and swaps `6` with `9`.
4. For an odd length, choose a fixed center digit from `0`, `1` or `8`. For an even length, the center falls between two digits.
5. Call the result $P$. Read its digits backwards to get $R$.

**Reversal and rotation do different things.** Reversing `619` gives `916`. Rotating `619` reverses the order and swaps `6` with `9`, giving `619` again. That extra swap is what lets a number have rotational symmetry without being a palindrome.

### Why leave so many zeros?

Choosing only a few digits keeps the number of combinations manageable as the target length grows. Keeping those digits near the center also leaves a long run of zeros just before the final `1` in **both** directions. Subtracting 1 turns that run into a known factor of $P-1$ or $R-1$. We use it in the proof.

### How the program chooses positions

A **layout** specifies which positions can vary. Uniform spacing puts the positions at regular intervals. A clustered layout puts some positions close together and leaves gaps between groups. Moving the positions changes which powers of ten contribute to the number, so it changes which candidates are divisible by small primes.

The program ranks fresh layouts with a short **pilot sieve**. It caches the counts and tries layouts with more survivors first. More survivors also mean more screening work, so the ranking alone cannot guarantee better odds per hour.

## 2. Eliminate repeated work

With $t$ independently chosen digits and a fixed center when needed, each layout has $5^t$ assignments. Two observations reduce the search.

- **Skip palindromes.** If every choice is `0`, `1` or `8`, reversal leaves the number unchanged. That removes exactly $3^t$ assignments.
- **Keep each reversal pair once.** Testing $(P,R)$ also answers the question for $(R,P)$. The program compares their candidate indices and keeps just one ordering.

This leaves $(5^t-3^t)/2$ distinct pairs within a layout. With ten choices, that gives 4,853,288 pairs before checking for overlap between clusters.

All clusters share the six innermost positions on each side. The four outer positions vary by cluster. When all four outer choices are zero, the same pair appears in every cluster. The program assigns these $(5^6-3^6)/2=7{,}448$ pairs to cluster 1, regardless of search order.

| Cluster | Pairs before sieving |
| --- | ---: |
| Cluster 1 | 4,853,288 |
| Each later cluster | 4,845,840 |

## 3. Sieve both directions

For each small prime $p$, discard any pair where $p$ divides either member. The program can do this without building millions of full-length integers.

### Meet in the middle

Split the ten choices into two groups of five. Each choice includes its rotated partner. Let $C$ be the fixed contribution from the outer digits and any center digit. Let $A$ and $B$ be the contributions from the two groups.

A candidate is divisible by $p$ exactly when

```math
(C+A)\bmod p=(-B)\bmod p.
```

For each sieve prime, the program does the following.

1. Compute the relevant powers of ten modulo $p$. Even a digit thousands of places from the end now contributes a small remainder.
2. Build two lists of just $5^5=3{,}125$ remainders each. Reuse partial sums as each new digit is added.
3. Store one list in a hash table and probe it with the other. Check the exact remainders to handle hash collisions, then mark the matching candidates as composite.

The speedup comes from **reusing each half across thousands of combinations**. Each sieve worker marks a private array of rejection flags. Combining those arrays at the end avoids locking a shared table on every match.

There is a shortcut for the reversal too. Because the candidate already has rotational symmetry, swapping every `6` with `9` gives the same result as reversing its digits. The program can look up the reversed assignment by index and check both rejection flags before constructing either large integer.

### How deep should the sieve go?

The main sieve removes pairs with small prime factors. An optional deeper pass tests the survivors against more primes. A deeper sieve pays off when the extra time spent sieving is less than the time saved on full-size Fermat tests. This tradeoff changes with the digit length and hardware.

## 4. Screen one direction first

For the first number $N$, compute $2^{N-1}\bmod N$. Fermat’s little theorem says every odd prime gives a remainder of 1.

- If the result differs from 1, discard the pair immediately.
- If the result is 1, run the same test on its reversal.
- If both pass, try to prove both prime. Some composite numbers also pass a Fermat test.

Most first candidates fail. Delaying the reversal test saves almost all of the work of a second full screening pass.

### Where the speedups come from

| Technique | What it saves |
| --- | --- |
| Repeated squaring | Read the exponent one bit at a time. Each bit needs a modular square and, for a set bit, a doubling because the base is 2. |
| Automatic CPU selection | The program compares GMP with a fast Fourier transform (FFT) implementation on sample inputs. If the results agree and the FFTW version is faster, it uses that version for large multiplications during screening. |
| Batched GPU screening | Metal on Apple GPUs and CUDA on NVIDIA GPUs process many first candidates together. The CPU checks surviving reversals and performs the final proofs. |
| Montgomery arithmetic | The GPU keeps intermediate values in a form that lets it reduce products using word operations instead of a full division after every square. |
| Metal tuning | Short trials compare batch sizes, work per launch and ways of sharing intermediate values. The program checks sample results against GMP and caches the selected settings. |
| Shared work queue | The GPU takes batches from the front and CPU workers take batches from the back. The faster side can claim more work without waiting for the slower side. |
| Checkpoints | Only completed batches move the saved boundaries. After an interruption, an unfinished batch can be retried without repeating the entire search. |

## 5. Turn the zeros into a primality proof

Take either candidate $N$. If subtracting 1 leaves at least $k$ trailing zeros, we know immediately that

```math
F=10^k=2^k5^k \quad\text{divides}\quad N-1.
```

That gives us a large, completely factored part of $N-1$ for free. We can use it without factoring the rest.

**First, restrict the possible factors.** The program uses the order argument behind [Pocklington’s theorem](https://t5k.org/prove/prove3_1.html). It tests small integers called *witnesses* to establish that every prime divisor of $N$ must be 1 modulo $F$. In decimal, each such divisor must end in $k-1$ zeros followed by a `1`.

**Then, rule out a composite factorization.** Both factors of any proposed split would have to end that way. When we multiply them, the leading digit and middle block of $N$ tell us what the product and sum of the two remaining parts must be. A perfect-square test tells us whether those parts can exist.

<details>
<summary><strong>The exact proof and how the program reuses one exponentiation</strong></summary>

### Write the candidate in three parts

Let $d$ be the target length, $w$ the width of the centered block including any padding, and $m$ its integer value. Set $k=(d-w)/2$, $F=10^k$ and $H=10^{w-1}$. Then

```math
N=10^{d-1}+mF+1=HF^2+mF+1.
```

The search leaves enough space around the block that $m<F$ and $H+1<F$. The same formula applies to the reversal using the reversed, fixed-width block.

### Check the witnesses

For each $q$ in $\{2,5\}$, find a base $a$ satisfying

```math
a^{N-1}\equiv1\pmod N,\qquad
\gcd\!\left(a^{(N-1)/q}-1,N\right)=1.
```

For any prime $p$ dividing $N$, the order of $a$ modulo $p$ is the smallest positive exponent that gives 1. The first check makes that order divide $N-1$. The second prevents it from dividing $(N-1)/q$. The order must therefore contain the full power of $q$ in $N-1$. Since the order divides $p-1$, applying this argument for both 2 and 5 gives $F\mid p-1$.

**One large exponentiation per base is enough.** Compute $x=a^{(N-1)/10}\bmod N$ once. Then check $x^{10}\equiv1\pmod N$. The program uses $x^5\equiv-1\pmod N$ for the 2 witness and $\gcd(x^2-1,N)=1$ for the 5 witness. One base can satisfy both tests, or each test can use a different base.

### Use the middle block

Here $F$ is smaller than $\sqrt N$, so the restriction on prime divisors alone leaves a gap. Every positive divisor is a product of primes congruent to 1 modulo $F$. A composite $N$ would therefore have a factorization

```math
N=(uF+1)(vF+1),\qquad u,v\ge1.
```

Expanding gives $uvF+u+v=HF+m$. Since $m<F$, we get $uv\le H$. Also, $(u-1)(v-1)\ge0$, so

```math
u+v\le uv+1\le H+1<F.
```

There is no carry into the next block. Comparing quotient and remainder forces $uv=H$ and $u+v=m$.

If $m>H+1$, that is already impossible. The general test uses the identity

```math
m^2-4H=(u+v)^2-4uv=(u-v)^2.
```

A negative value or a nonsquare rules out every such factorization. This check uses only the middle block and its width, so the program can do it before spending time on witness searches.

</details>

The program reports a pair only after checking the full digit strings and proving **both** numbers prime. The proof file records the blocks, formulas, witnesses and decimal expansions. The [verification instructions in the README](README.md#verify-both-primes) show how to check the published pair without repeating the search.
