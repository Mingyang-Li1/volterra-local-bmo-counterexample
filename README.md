# Bounded Volterra Operators and a Local BMO Counterexample for Dirichlet Series

**MSC 2020:** Primary 30B50; Secondary 30H35, 47B38

This repository hosts a short note answering a question of Brevig, Perfekt, and Seip in the negative by constructing a prime-supported Dirichlet series symbol whose Volterra operator is compact on $`\mathscr{H}^2`$, yet whose vertical limits almost surely fail to have bounded mean oscillation locally.

## Main Result

- **Theorem 1.1 & Remark 3.1:** There exists a Dirichlet series $`g \in \mathscr{H}^2`$, supported on the primes and absolutely convergent in the right half-plane $`\mathbb{C}_0`$ ($`\mathrm{Re}(s) > 0`$), such that the associated Volterra operator $`T_g`$ is bounded—and in fact compact—on $`\mathscr{H}^2`$ with exact operator norm $`\|T_g\|_{\mathscr{H}^2 \to \mathscr{H}^2} = \|g\|_{\mathscr{H}^2}`$, yet for Haar-almost every character $`\chi \in \mathbb{T}^\infty`$, the radial boundary limit $`g_\chi(it) = \lim_{\sigma \downarrow 0} g_\chi(\sigma + it)`$ exists for Lebesgue-almost every $`t \in [0, 4\pi]`$ and satisfies $`t \mapsto g_\chi(it) \notin \mathrm{BMO}([0, 4\pi])`$.

The construction combines a deterministic $`\ell^2`$ coefficient sequence extracted from Gaussian analytic functions in $`H^2(\mathbb{D}) \setminus \mathrm{BMOA}(\mathbb{D})`$ (Nishry–Paquette) with explicit short-interval prime estimates (Dusart) to approximate integer frequencies by logarithms of primes.

## Formal Verification

This note has passed formal verification in **Lean 4**.

## Files

- `Volterra Local Bmo Counterexample.pdf` — Full note (6 pages).

## Contact

- `2023302012016@whu.edu.cn`
