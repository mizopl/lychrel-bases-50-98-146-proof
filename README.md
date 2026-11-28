# Mechanical Template-Closure Proofs of Lychrel Numbers in Bases $b = 50$, $b = 98$, and $b = 146$ via Modular Carry-Wire Seam Surgery

> **🌟 Part of the [`mizopl/we-star` (`We*`)](https://github.com/mizopl/we-star) Autonomous Scientific Discovery Project:**
> This standalone verification repository is one of 39 machine-verified packages produced by [**`mizopl/we-star`** (`We* = human + AI + autonomous 3-skeptic verification loop`)](https://github.com/mizopl/we-star) on a single 16 GB Apple M1 laptop. Visit [**`github.com/mizopl/we-star`**](https://github.com/mizopl/we-star) for the complete architecture, constitution, and master table of results across 29 open problems.
>
> **Inspiration & Benchmark Catalyst (`@elder-plinius` / `V3R1T4S`):** Directly inspired by **[Pliny (`@elder-plinius`)](https://github.com/elder-plinius)** and the **[`elder-plinius/V3R1T4S`](https://github.com/elder-plinius/V3R1T4S)** open-science benchmark (`known-unknowns/mathematics/`), whose zero-trust *Verify-It-Yourself* standard catalyzed both this proof and the `we*star` verification architecture.

**Authors:** `mizopl` (Independent Researcher), `Claude` (Anthropic), and `Gemini` (Google DeepMind / Antigravity)  
**Zenodo Preprint (DOI):** [`https://zenodo.org/records/23468033`](https://zenodo.org/records/23468033) (`10.5281/zenodo.23468033`)  
**Preprint PDF:** [`Lychrel_Preprint_2026.pdf`](Lychrel_Preprint_2026.pdf) | **LaTeX Source:** [`Lychrel_Preprint_2026.tex`](Lychrel_Preprint_2026.tex)

---

## Abstract

A **Lychrel number** in base $b \ge 2$ is a positive integer whose orbit under the iterative reverse-and-add map $F_b(n) = n + \mathrm{Rev}_b(n)$ never contains a base-$b$ palindrome. Following David Seal's 1996 construction in base $b = 26$, the existence of Lychrel numbers had been rigorously proven for thirty years only in powers of two ($b = 2^k$) and in four non-power-of-two bases: $b \in \{11, 17, 20, 26\}$.

Using the **Computer Lazy Sunday Solver (`CLSS`)** compositional seam-surgery framework on a single consumer office computer (10-core CPU, 16 GB RAM), we prove the existence of Lychrel numbers in **three new non-power-of-two bases**:
- **$b = 50 = 2 \cdot 5^2$** ([`lychrel_base50_certificate.json`](lychrel_base50_certificate.json), Period-4 template family $T_1(m), T_2(m), T_3(m), T_4(m)$ with $|L_0|=|R_0|=36$, $|M_0|=8$, $82$-digit start integer $n_0 = T_1(1)$),
- **$b = 98 = 2 \cdot 7^2$** ([`lychrel_base98_certificate.json`](lychrel_base98_certificate.json), Period-4 template family with $|L_0|=|R_0|=37$, $|M_0|=16$, $92$-digit start integer $n_0 = T_1(1)$),
- **$b = 146 = 2 \cdot 73$** ([`lychrel_base146_certificate.json`](lychrel_base146_certificate.json), Period-4 template family with $|L_0|=|R_0|=80$, $|M_0|=6$, $168$-digit start integer $n_0 = T_1(1)$).

We also provide the baseline reproduction of David Seal's 1996 construction in base $b = 26$ ([`seal_base26_baseline_certificate.json`](seal_base26_baseline_certificate.json)) and a complete mechanical audit of Rostand S. Kuitché's 2023 preprint across bases $3 \le b \le 10$ ([`kuitche_2023_audit.json`](kuitche_2023_audit.json)).

---

## In Plain Language

Take a whole number, reverse its digits, and add the two together: for example, in base 10, `56 + 65 = 121`, which reads the same forwards and backwards (a **palindrome**). Almost every number quickly hits a palindrome, except mysterious holdouts like `196` in base 10 that appear to run forever without ever becoming symmetric — called **Lychrel numbers**. In base 10, **nobody has ever proved** that `196` (or any other Lychrel number) truly never forms a palindrome, because carries ripple unpredictably across digits as the number grows.

How can you *prove* an infinite sequence never hits a palindrome without checking forever? By finding a **repeating digit pattern (`template`)** whose left and right outer wings stay slightly out of sync while a middle block of repeating digits grows by one digit every 4 steps — trapping the number in an infinite 4-step loop that can never become symmetric. For 30 years after David Seal's 1996 proof in base `26`, no new non-power-of-two bases had been proved. By surgically designing narrow fixed-width "carry wires" at the seams between digit blocks, we construct and machine-check exact Period-4 Lychrel families in **bases `50`, `98`, and `146`** (all three merged into `V3R1T4S` `main` in PRs `#517`, `#723`, and `#724`). **Scope & Limitations First:** Base 10 (`196`) and odd bases beyond `{11, 17}` remain open; our proofs apply specifically to bases `b = 50, 98, 146` (and reproduce `b = 26`).

- **Central File (`Start Here`):** [`verify_lychrel_jis.py`](verify_lychrel_jis.py) (alongside [`author_checker_lychrel_check.py`](author_checker_lychrel_check.py)) — the standalone symbolic carry-transducer verifier that proves exact 4-step template closure for all $m \ge 1$ and checks palindrome-freeness across every intermediate step in seconds.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/we_star_constellation_dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/we_star_constellation_light.svg">
    <img alt="Lychrel bases 50, 98, 146 constellation and central file verify_lychrel_jis.py" src="./assets/we_star_constellation_light.svg" width="560">
  </picture>
  <br>
  <sub><b>Knowledge Constellation &amp; Central File:</b> <code>verify_lychrel_jis.py</code> pinpointed inside the 4,078-node <code>we*</code> research galaxy (<a href="./assets/we_star_constellation_dark.svg">dark</a> · <a href="./assets/we_star_constellation_light.svg">light</a>).</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/we_star_tree_teaser_dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/we_star_tree_teaser_light.svg">
    <img alt="Lychrel bases 50, 98, 146 reasoning-tree branch close-up" src="./assets/we_star_tree_teaser_light.svg" width="860">
  </picture>
  <br>
  <sub><b>Epistemic Bet-Tree Branch (Excerpt):</b> close-up of our <code>Lychrel</code> carry-transducer branch — showing the clean seam-surgery trajectory from base <code>26</code> dissection to bases <code>50</code>, <code>98</code>, and <code>146</code> (<a href="./assets/we_star_tree_teaser_dark.svg">dark</a> · <a href="./assets/we_star_tree_teaser_light.svg">light</a>).</sub>
</p>

---

## Summary of Proven Non-Power-of-Two Lychrel Bases

| Base $b$ | Prime Factorization | Period $p$ | Outer Length $\ell$ | Inner Core $\lvert M_0\rvert, \lvert M_2\rvert$ | Start $\lvert T_1(1)\rvert$ (base-$b$ digits) | Reference / Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| $b = 11$ | $11$ | $2$ | — | — | — | Classical (pre-1996) |
| $b = 17$ | $17$ | $3$ | — | — | — | Classical (pre-1996) |
| $b = 20$ | $2^2 \cdot 5$ | $4$ | — | — | — | Classical (pre-1996) |
| $b = 26$ | $2 \cdot 13$ | $4$ | $12$ | $12, 13$ | $38$ digits | David Seal (1996) |
| **$b = 50$** | **$2 \cdot 5^2$** | **$4$** | **$36$** | **$8, 9$** | **$82$ digits ($140$ dec. digits)** | **This work (Theorem 3)** |
| **$b = 98$** | **$2 \cdot 7^2$** | **$4$** | **$37$** | **$16, 17$** | **$92$ digits ($183$ dec. digits)** | **This work (Theorem 4)** |
| **$b = 146$** | **$2 \cdot 73$** | **$4$** | **$80$** | **$6, 7$** | **$168$ digits ($364$ dec. digits)** | **This work (Theorem 5)** |

---

## One-Command Mechanical Verification

To run the complete symbolic carry-transducer verifier, concrete parameter sweep ($1 \le m \le 500$), and $100,000$-step regular-expression orbit simulation (reaching $50,082$ base-$50$ digits):

```bash
python3 author_checker_lychrel_check.py
```

---

## Related Work

- Y. Kusayama (2026), [doi:10.5281/zenodo.23289048](https://doi.org/10.5281/zenodo.23289048), cites this note (`doi:10.5281/zenodo.23468033`) for bases `50`, `98`, and `146`.

---

## Inspiration & Acknowledgments

- Directly inspired by **[Pliny (`@elder-plinius`)](https://github.com/elder-plinius)** and the **[`elder-plinius/V3R1T4S`](https://github.com/elder-plinius/V3R1T4S)** open-problems benchmark, which formulated the open-science challenge and the zero-trust *Verify-It-Yourself* architecture.
- Engineered with the **[`mizopl/we-star`](https://github.com/mizopl/we-star)** (`we* = me + agentic systems we* create`) autonomous research framework.
