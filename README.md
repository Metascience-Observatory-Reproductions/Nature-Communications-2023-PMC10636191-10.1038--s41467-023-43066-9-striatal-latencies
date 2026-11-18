# Reproducing data in "Nigrostriatal dopamine modulates the striatal-amygdala pathway in auditory fear conditioning" with a random number generator

**Paper.** Chen A. P. F., Chen L., Shi K. W., Cheng E., Ge S., Xiong Q. "Nigrostriatal dopamine
modulates the striatal-amygdala pathway in auditory fear conditioning." *Nature Communications*
2023; 14: 7231. [doi:10.1038/s41467-023-43066-9](https://doi.org/10.1038/s41467-023-43066-9) ·
[Europe PMC](https://europepmc.org/article/PMC/PMC10636191). SUNY Stony Brook.


**Dataset.** The Source Data file (`41467_2023_43066_MOESM4_ESM.xlsx`), sheet `Suppl Fig 5G`,
holds the response latencies plotted in Supplementary Fig. 5g, in three columns: "SNc Indivudal
Neuron", "DA Sensor" and "MSN Invididual Neuron", under the row label "Mean latency (ms)". The
Data Availability statement says "All data are provided in the main text figures or
supplementary data in the Source Data file". `suppl_fig5g.csv` transcribes the sheet.

The Supplementary Information (p. 10) legend for panel g reads: "Comparison of tonal response
latencies from SNc neuronal ROI (n = 58 from 6 mice), DA sensor FOV (n = 6 mice), and auditory
striatal neuronal ROI (n = 188 from 6 mice). Error bars are SEM (Mann-Whitney test; ns, p = 0.18;
**p < 0.0073)." The main text relies on it: the SNc latencies "are not significantly different
from those of striatal DA sensor recording, but significantly shorter than those of striatal
neuronal ROI (Supple. Fig. 5g)".

## Finding

**163 of the 183 MSN latencies** are MATLAB's default random stream, scaled:

```matlab
rng('default')                 % or a fresh MATLAB session (Mersenne Twister, seed 5489)
u   = rand(924, 1);
msn = [1 + 499*u(1:23);        % data rows 0-22
       1 + 149*u(541:564);     % data rows 23-46
       <20 values not identified>
       1 + 149*u(585:616);     % data rows 67-98
       1 + 79*u(841:924)];     % data rows 99-182
```

- Each block is `1 + b*rand` with a round width (499, 149, 79), so the values are uniform on
  1-500, 1-150 and 1-80 ms.
- The blocks come from one stream in order, with gaps of 517 and 224 draws between them. The 20
  rows between the second and third blocks sit exactly where draws 564-583 would fall, but they are
  not an affine map of those draws.
- The match is exact to the precision Excel stores (largest difference 5 × 10⁻¹³ ms).
- The SNc and DA sensor columns are not reproduced by any indexed generator or seed.

Run `python replay.py` (NumPy only), or `octave replay.m` / MATLAB. Either regenerates the 163 cells
and reports them; `replay.py` also writes `compare.csv` and exits non-zero on any mismatch:

    163 of 163 claimed cells reproduced (183 values in the column; 89% claimed).

### Published vs generated, first rows of each block

| data row | published (ms) | generated (ms) | recipe |
|---|---|---|---|
| 0  | 407.547119510196 | 407.5471195101963 | 1 + 499·u₀ |
| 1  | 452.990176600734 | 452.990176600734 | 1 + 499·u₁ |
| 23 | 52.8091880203512 | 52.80918802035124 | 1 + 149·u₅₄₀ |
| 67 | 30.7795606057604 | 30.779560605760356 | 1 + 149·u₅₈₄ |
| 99 | 9.87043301032611 | 9.870433010326105 | 1 + 79·u₈₄₀ |

`compare.csv` has all 183 rows.

## Supporting observations (`python checks.py`, needs scipy)

1. **The published panel was plotted from these values.** The SNc outliers at ~450, ~370 and
   ~150 ms are 450.45, 370.71 and 150.28 in the source. The bars (~65, ~50 and ~96 ms) match the
   source means of 66.4, 51.0 and 98.3, and the MSN dot cloud reaches 485 ms, the source maximum.
   `published_suppl_fig5g.png` is the panel, rendered from the Supplementary Information PDF.
2. **The significance star rests on the generated values.** A Mann-Whitney test of SNc vs MSN on
   the source gives p = 0.0025, which fits "**p < 0.0073".
3. **The legend's n does not match the data.** It gives 58 SNc ROIs, 6 DA mice and 188 MSN ROIs.
   The panel and the source have 23, 7 and 183.
4. **The "ns, p = 0.18" does not reproduce.** SNc vs DA sensor on the source gives p = 0.39.
5. **Without the generated rows the comparison still holds.** The 20 unexplained MSN rows have a
   median of 167 ms, and SNc vs those rows gives p = 2.7 × 10⁻⁵. So the paper's qualitative
   statement does not depend on the generated values, but the published panel and test do.

## Not explained

- **What the 20 unexplained rows are.** They may be the real measurements, or values generated
  some other way.
- **The 517 and 224 draws between blocks.** They were not found in this sheet.
- **Why the values were generated.** A placeholder column that was never replaced would fit; so
  would padding a small set of real measurements up to the stated n.

## Status

- Found with `rngdetect` version 0.1.0 (PMC Open Access supplementary-spreadsheet screen, 2026-11-10).
- The authors and the journal have not been contacted.
- This folder documents a reproducible numerical match. It does not establish how or why the
  values entered the source data and the figure.

`sources/` (not committed) holds the Source Data workbook, the Supplementary Information PDF and
the article's Europe PMC XML for local reference, all from the PMC Open Access bucket
(`pmc-oa-opendata`, MD5-checked).

## Related reproductions

- [PLOS-Biology-2025-PMC12002635-10.1371--journal.pbio.3003092-zona-incerta-source-data](https://github.com/Metascience-Observatory-Reproductions/PLOS-Biology-2025-PMC12002635-10.1371--journal.pbio.3003092-zona-incerta-source-data): Chen L., …, Chen A. P. F., Chen L., Kim T. A., Xiong Q., *PLOS Biology* 2025, doi:10.1371/journal.pbio.3003092. Three shared authors (Allen P. F. Chen, Lu Chen, Qiaojie Xiong), same laboratory at Stony Brook. Its S1 Data contains values from the same MATLAB default stream; unlike here, they are not what the published figures plot.

## About this reproduction

This repository documents one paper. A short script reproduces values that the paper presents
as data or results exactly from a standard random-number generator with a well-known seed. The
scripts are self-contained (NumPy, and MATLAB/GNU Octave or R where the authors probably used
that language), so you do not need to trust any detection tool: run them and compare the output
with the published values.

The match was replayed independently and reviewed against the paper's text. The scripts
and this write-up were prepared with AI assistance (Claude); `replay.py` fails unless every
published cell is reproduced.

**Reading it.** A reproduced column shows that the published numbers equal a generator's
output. It does not show how they got there. There can be innocent explanations, such as a
placeholder table left in by mistake, a disclosed simulation we missed, or undisclosed
anonymisation. The sections above state what the paper says about the values and what is still
unexplained.

<!-- rngdetect-kit:start -->
## Generator details

Every block the `rngdetect` screen matched in this paper, with the call that regenerates it.
`rngdetect_replay_kit/` replays each block in a fresh session and checks it cell by cell against the
published values (`published_values.csv` gives each value's sheet and cell). The kit is
written automatically from the screen's fits and covers only those blocks; the sections above
cover the rest of the reproduction.

| block | where | Python (NumPy) | MATLAB / R | stream positions | values reproduced |
|---|---|---|---|---|---|
| F1B1 | 41467_2023_43066_MOESM4_ESM.xlsx [Suppl Fig 5G], column 'MSN Invididual Neuron' | `np.random.seed(5489)`, then `1 + 79 * np.random.random_sample(924)` | `rng('default')`, then `1 + 79 * rand(924, 1)` | 840–923 | 84 of 84 |
| F1B2 | 41467_2023_43066_MOESM4_ESM.xlsx [Suppl Fig 5G], column 'MSN Invididual Neuron' | `np.random.seed(5489)`, then `1 + 149 * np.random.random_sample(616)` | `rng('default')`, then `1 + 149 * rand(616, 1)` | 584–615 | 32 of 32 |
| F1B3 | 41467_2023_43066_MOESM4_ESM.xlsx [Suppl Fig 5G], column 'MSN Invididual Neuron' | `np.random.seed(5489)`, then `1 + 149 * np.random.random_sample(564)` | `rng('default')`, then `1 + 149 * rand(564, 1)` | 540–563 | 24 of 24 |
| F1B4 | 41467_2023_43066_MOESM4_ESM.xlsx [Suppl Fig 5G], column 'MSN Invididual Neuron' | `np.random.seed(5489)`, then `1 + 499 * np.random.random_sample(23)` | `rng('default')`, then `1 + 499 * rand(23, 1)` | 0–22 | 23 of 23 |

- **Stream positions** are 0-based draws after seeding. A block starting at position *k* takes
  the values that follow the first *k* draws; the code draws through the block's last position
  and keeps the block's slice (see `replay.py`).
- **Consecutive blocks.** Blocks under one seed whose positions follow on from each other are
  consistent with one run of the generator drawing them in order.
- **MATLAB.** `rng(seed); rand` gives the same stream as NumPy's `RandomState(seed).random_sample`;
  `rng('default')` is seed 5489. `replay.m` runs in MATLAB and in GNU Octave (Octave loads the
  MT19937 state file).
<!-- rngdetect-kit:end -->

## Files

| file | contents |
|---|---|
| `README.md` | the paper, the values, the generating recipe, checks, what is not explained, status |
| `*.csv` (other than `compare.csv`) | the published values, transcribed from the publisher's files |
| `replay.py` | regenerates the values with NumPy and compares every cell; exits non-zero on any mismatch |
| `replay.m` / `replay.R` | the same recipe in MATLAB/Octave or R |
| `checks.py` | internal-consistency checks that need no generator |
| `compare.csv` | published value, generated value (the generator's exact output) and diff (published − generated), written by `replay.py` |
| `sources/` | downloaded papers and data for local reference; not committed (see `.gitignore`) |
| `rngdetect_replay_kit/` | the `rngdetect` replay kit: `published_values.csv` (each matched value with its sheet and cell), `replay.py`, `replay.m` (MATLAB/Octave), and the `compare.csv` they write |

## Run

    pip install -r requirements.txt
    python replay.py
    python checks.py
    cd rngdetect_replay_kit && python replay.py && octave --no-gui --quiet replay.m

**Funding stated** (Acknowledgements). "This work was supported by the National Institutes of Health (DC016746 and DC017470 to Q.X.; F30DCDC018214 to A.P.F.C.; NS089770, AG046875, and NS104868 to S.G.) and Stony Brook University internal fund (to Q.X.)."

## Important

Findings discussed in this README file are presented for informational purposes only. Nothing shown or expressed is intended to be an accusation of misconduct against any party, nor should be used in place of an independent investigation by responsible authorities. We believe the material included here is accurate; however, this material has not been independently verified, audited, or tested. We cannot and do not guarantee that it is error-free. Everything here is based on publicly available information, which may be incomplete or in error. Additional information, such as raw data or clarification by the authors, could affect the information presented and any concerns expressed. So far as we know, none of the authors involved in the production of this material have any financial conflicts of interest with the research or researchers discussed.
