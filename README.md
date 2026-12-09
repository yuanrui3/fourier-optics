# Fourier-optics intuition benchmark

CPU-only numerical groundwork and Gate 1 review material. No models have been
evaluated, no test items have been used, and no paid requests have been made.

## View and share the reports

**[Open the public review site](https://yuanrui3.github.io/fourier-optics/)** — no
download, installation, or GitHub sign-in is needed.

- [Gate 1 question gallery](https://yuanrui3.github.io/fourier-optics/reports/gate1/):
  72 development examples, six family contact sheets, linear-display controls,
  and expandable reviewer answers/provenance.
- [Mathematical research and audit](https://yuanrui3.github.io/fourier-optics/reports/math-research-2026-11-18/):
  derivations, recent research, simulation figures, and numerical diagnostics.

Share these website links with peers. GitHub's repository file view displays
HTML source rather than the rendered reports. The reports are static review
documents and do not collect or submit answers.

For offline viewing, download and extract the **whole repository ZIP**, then
open `index.html` in a browser. Keep its folders intact so images and links work.
Python is needed only to regenerate the simulations, not to read the reports.

## License

The [MIT License](LICENSE) covers original source code only. Research reports,
review galleries, stimulus material, figures, and third-party material retain
their applicable existing terms.

## Reproduce

From this folder in PowerShell:

```powershell
.\run.cmd validate   # analytic checks and numerical invariants
.\run.cmd gate1      # validation, 72 dev examples, audit and contact sheets
.\run.cmd audit      # regenerate item records and verify saved image hashes
```

The launcher uses the installed Codex Python bundle read-only if available.
For a different interpreter, run `python -B -m fourierbench gate1` directly.
Runtime used here: Python 3.12.14,
NumPy 2.3.5 and Pillow 13.0.0; package versions are pinned in requirements.txt.
The simulator depends only on NumPy. Pillow handles image layout, not optics.
Arial font hashes are captured because font rasterization affects PNG bytes.
Nothing starts a background service or changes system configuration.

Each command recreates its reported numbers. `reports/validation.json` stores
measured values, expectations, errors and fixed tolerances. The gallery manifest
stores question text, option order, correct and foil labels, geometry, display
hashes and PNG hashes. Build provenance records source hashes and versions.

## Read next

- [Related work and overlap decision](docs/related.md)
- [Physical and display conventions](docs/conventions.md)
- [Gate 1 report](reports/gate1.md)
- [Mathematical research and audit, 18 November 2026](https://yuanrui3.github.io/fourier-optics/reports/math-research-2026-11-18/) — recent primary research, derivations, and independent numerical diagnostics; reproduce with `.\run-research.cmd`.
- [Predictions and remaining work](PLAN.md)
- [Decision log](LOG.md)

Gate 1 is awaiting the owner's physics/visibility review. Full dev/test generation,
text twins, visibility and position controls, model adapters, pilot evaluation,
bootstrap analysis and the final findings report follow approval. The current
static page is a review gallery, not the Gate 3 model-results page.

## Website publishing

GitHub Pages serves the root (`/`) of `codex/initial-publication`. The root
`.nojekyll` file preserves the existing static HTML and relative asset paths.
Push updated report artifacts to that branch to update the public site;
deployment status is available in the repository's Actions tab. No custom
domain, paid hosting, or external preview service is required.
