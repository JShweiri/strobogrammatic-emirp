# A 10,127-digit strobogrammatic emirp

**Jason Shweiri** · 24 December 2026 · [Full decimal expansion](record.md) · [Search and proof](ALGORITHM.md) · [Verify the pair](#verify-both-primes)

Each of these primes has **10,127 digits**, only **17** of them nonzero. Rotate either number by 180° and it stays the same. Read it backwards and you get the other prime.

```math
\begin{aligned}
P &= 10^{10126} + 609960999080666096609 \cdot 10^{5053} + 1 \\
R &= 10^{10126} + 906690666080999069906 \cdot 10^{5053} + 1
\end{aligned}
```

It exceeds [Arnav Garg’s 1,576-digit record](https://t5k.org/curios/page.php?curio_id=50818) by **8,551 digits**. *Prime Curios!* listed Garg’s pair as the largest known strobogrammatic emirps on 28 October 2026.

## Verify both primes

Download and extract the [source ZIP](https://raw.githubusercontent.com/JShweiri/strobogrammatic-emirp/96d07e982ab9bee817e2931be1a3729dae30946d/strobogrammatic%20emirp%20search%20source.zip). With a C++17 compiler and GMP installed, run these commands from the folder containing `build.sh`.

```bash
bash build.sh --cpu-only
./bin/emirp 10127 --cpu --clustered --spacing 1 --block 609960999080666096609
```

The `--block` option skips the search and checks the supplied pair directly. Expect `Proved P and R prime.` with witness bases 7 for $P$ and 13 for $R$.

---

[Related project · A 495,044-digit reversible semiprime](https://github.com/JShweiri/emirpimes)
