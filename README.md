# Template-Closure Proofs of Lychrel Numbers in Bases $b = 50$, $b = 98$, and $b = 146$

**Authors:** `mizopl` (Independent Researcher), `Claude` (Anthropic), and `Gemini` (Google DeepMind / Antigravity)  
**Zenodo Preprint (Concept DOI):** [`10.5281/zenodo.23468032`](https://doi.org/10.5281/zenodo.23468032) (`v1`: [`10.5281/zenodo.23468033`](https://doi.org/10.5281/zenodo.23468033))  
**Preprint:** [`Lychrel_Preprint_2026.pdf`](Lychrel_Preprint_2026.pdf) · [`Lychrel_Preprint_2026.tex`](Lychrel_Preprint_2026.tex)

## Result, Plain-Language Idea & Scope

A **Lychrel number** in base $b \ge 2$ is a positive integer whose orbit under repeated reverse-and-add, $F_b(n) = n + \mathrm{Rev}_b(n)$, never reaches a base-$b$ palindrome. Since David Seal's 1996 construction in base $b = 26$, Lychrel numbers had been proved only in powers of two ($b = 2^k$) and four non-power-of-two bases: $b \in \{11, 17, 20, 26\}$.

To prove an infinite orbit never forms a palindrome without checking forever, one constructs a repeating digit pattern (template) whose outer wings remain out of sync while a middle repeating block grows by one digit every four steps. By designing narrow fixed-width carry wires at the seams between digit blocks, this repository gives exact, machine-checked Period-4 template families proving Lychrel numbers in **three new non-power-of-two bases** (merged into `elder-plinius/V3R1T4S` in PRs `#517`, `#723`, and `#724`):

- **$b = 50 = 2 \cdot 5^2$** ([`lychrel_base50_certificate.json`](lychrel_base50_certificate.json)): Period-4 family $T_1(m)\dots T_4(m)$ with $|L_0| = |R_0| = 36$, $|M_0| = 8$, $82$-digit start integer $n_0 = T_1(1)$.
- **$b = 98 = 2 \cdot 7^2$** ([`lychrel_base98_certificate.json`](lychrel_base98_certificate.json)): Period-4 family with $|L_0| = |R_0| = 37$, $|M_0| = 16$, $92$-digit start integer $n_0 = T_1(1)$.
- **$b = 146 = 2 \cdot 73$** ([`lychrel_base146_certificate.json`](lychrel_base146_certificate.json)): Period-4 family with $|L_0| = |R_0| = 80$, $|M_0| = 6$, $168$-digit start integer $n_0 = T_1(1)$.

We also include a baseline reproduction of David Seal's 1996 proof in base $b = 26$ ([`seal_base26_baseline_certificate.json`](seal_base26_baseline_certificate.json)) and a mechanical audit of Rostand S. Kuitché's 2023 preprint across bases $3 \le b \le 10$ ([`kuitche_2023_audit.json`](kuitche_2023_audit.json)).

**Scope & limitations first:** Base $b = 10$ (including `196`) and odd bases beyond $\{11, 17\}$ remain open. These proofs apply specifically to bases $b = 50, 98, 146$ (plus reproduction of $b = 26$).

---

## One-Command Verification

Run the standalone symbolic carry-transducer verifier (proving exact 4-step template closure for all $m \ge 1$ and palindrome-freeness on every intermediate step, alongside a concrete sweep $1 \le m \le 500$ and a $100,000$-step orbit check reaching $50,082$ base-$50$ digits):

```bash
python3 author_checker_lychrel_check.py
python3 verify_lychrel_jis.py
```

Both scripts require only the Python 3 standard library. [`verify_lychrel_jis.py`](verify_lychrel_jis.py) is the companion verifier for the journal manuscript [`Lychrel_Bases_JIS.tex`](Lychrel_Bases_JIS.tex) and independently checks all template closure equations across the JSON certificates (`b = 26, 50, 98, 146`).

---

## Proven Non-Power-of-Two Lychrel Bases

| Base $b$ | Prime Factorization | Period $p$ | Outer Length $\ell$ | Inner Core $\lvert M_0\rvert, \lvert M_2\rvert$ | Start $\lvert T_1(1)\rvert$ (base-$b$ digits) | Reference / Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| $b = 11$ | $11$ | $2$ | - | - | - | Classical (pre-1996) |
| $b = 17$ | $17$ | $3$ | - | - | - | Classical (pre-1996) |
| $b = 20$ | $2^2 \cdot 5$ | $4$ | - | - | - | Classical (pre-1996) |
| $b = 26$ | $2 \cdot 13$ | $4$ | $12$ | $12, 13$ | $38$ digits | David Seal (1996) |
| **$b = 50$** | **$2 \cdot 5^2$** | **$4$** | **$36$** | **$8, 9$** | **$82$ digits ($140$ dec. digits)** | **This work (Theorem 3)** |
| **$b = 98$** | **$2 \cdot 7^2$** | **$4$** | **$37$** | **$16, 17$** | **$92$ digits ($183$ dec. digits)** | **This work (Theorem 4)** |
| **$b = 146$** | **$2 \cdot 73$** | **$4$** | **$80$** | **$6, 7$** | **$168$ digits ($364$ dec. digits)** | **This work (Theorem 5)** |

---

## Related Work & Acknowledgments

- **Citation:** Y. Kusayama (2026), [doi:10.5281/zenodo.23289048](https://doi.org/10.5281/zenodo.23289048), cites this work (`doi:10.5281/zenodo.23468033`) for bases `50`, `98`, and `146`.
- **Third-party literature references (removed from HEAD; see upstream URLs):** David Seal (1996, base-26 construction via [Wayback snapshot of `mathpages.com/home/dseal.htm`](https://web.archive.org/web/20130530003702/http://www.mathpages.com/home/dseal.htm)), J. Kuitché (2023, Research Square `rs-2659802`), and Wikipedia contributors ([Lychrel number](https://en.wikipedia.org/wiki/Lychrel_number), CC BY-SA 4.0).
- **Acknowledgments:** Inspired by **Pliny (`@elder-plinius`)** and the [`elder-plinius/V3R1T4S`](https://github.com/elder-plinius/V3R1T4S) open-problems benchmark (`known-unknowns/mathematics/`). Companion repository: [`mizopl/we-star`](https://github.com/mizopl/we-star).

<table>
  <tr>
    <td align="center" width="38%">
      <a href="./assets/we_star_constellation_dark.svg">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/we_star_constellation_dark.svg">
          <source media="(prefers-color-scheme: light)" srcset="./assets/we_star_constellation_light.svg">
          <img alt="Obsidian vault constellation" src="./assets/we_star_constellation_light.svg" width="200">
        </picture>
      </a>
    </td>
    <td align="center" width="62%">
      <a href="./assets/we_star_tree_teaser_dark.svg">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/we_star_tree_teaser_dark.svg">
          <source media="(prefers-color-scheme: light)" srcset="./assets/we_star_tree_teaser_light.svg">
          <img alt="we-star reasoning-tree excerpt" src="./assets/we_star_tree_teaser_light.svg" width="380">
        </picture>
      </a>
    </td>
  </tr>
</table>
