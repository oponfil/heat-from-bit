# Heat from Bit: The Thermodynamic Price of Objective Collapse

**Author:** Oleg Ponfilenok · Independent researcher

Objective collapse, if it exists, destroys the coherence between branches. The manuscript asks what then happens to the branch entropy and whether heat is needed for it. The answer is a general inequality: for every nat of coherence destroyed in a body in thermal equilibrium, the body receives at least $kT$ of energy, either from the absorbed particle or from the act of collapse itself. For an absorbed photon the energy of the photon covers almost everything. What remains is a small residual extra heat, set by the number of thermal degrees of freedom the energy has reached by the moment of collapse. The paper derives it, bounds it from existing radiometry, and proposes an experiment.

| Language | Source | PDF |
|----------|--------|-----|
| Russian | [`heat_from_bit_ru.tex`](heat_from_bit_ru.tex) | [`heat_from_bit_ru.pdf`](heat_from_bit_ru.pdf) |
| English | [`heat_from_bit_en.tex`](heat_from_bit_en.tex) | [`heat_from_bit_en.pdf`](heat_from_bit_en.pdf) |

The two versions have the same sections, formulas, numbers and references. Earlier versions of the paper, which predicted a large additional heating, are kept in the git history (tag `heating-hypothesis` and later commits).

## Summary

- **Three quantities.** The entropy of the whole system is $S=S_{\mathrm{th}}+S_{\mathrm{br}}-I$: thermodynamic entropy plus branch entropy minus coherence information. We assume that it does not decrease under objective collapse.
- **Hypothesis.** When one branch is left after the loss of coherence, the branch entropy becomes thermodynamic and requires heat $kT$ per nat (the Heat from Bit hypothesis, the scenario with heating). In the scenario without heating the branches remain.
- **Apparent conflict.** A 10 μm photon spread over 196,000 pixels of a microbolometer array at 300 K has 17.6 bits of branch entropy before absorption, while its energy opens only 6.9 bits of room in the array.
- **Counting rule.** By the moment of collapse the branches are distinguishable states of the body: paths that leave the body in the same states make up one branch, as in the two-slit experiment. Counting branches by paths is rejected; for alternatives closer than a wavelength it is excluded, by our estimate, by calorimetry and radiometry.
- **General inequality.** $E+Q_{\mathrm{c}}\ge kT\,I$: the energy from the particle plus the energy from the act of collapse is at least $kT$ per nat of destroyed coherence. If the branches are stable, the particle pays; if they are not, the act itself heats the body, which is the known heating under measurement of a non-conserved quantity (as in GRW and CSL).
- **Residual effect.** Let the particle be coherent over a spot of $N_{\mathrm{spot}}$ cells (thermal degrees of freedom) and let its energy have spread over a pixel of $N_{\mathrm{pixel}}$ cells by the moment of collapse. The superposition counts the uncertainty over the whole spot, but after collapse it has to fit into one heated pixel. The shortage is the smaller of $\tfrac12(E/kT)^2(1/N_{\mathrm{pixel}}-1/N_{\mathrm{spot}})$ and $\ln(N_{\mathrm{spot}}/N_{\mathrm{pixel}})$ nats; for a small shortage and a large spot the extra heat is the fraction $(E/kT)/(2N_{\mathrm{pixel}})$ of the particle energy.
- **Bounds.** Existing radiometry gives, by our conditional estimate, $N_{\mathrm{pixel}}>4\times10^{3}$ for a room-temperature receiver and up to $N_{\mathrm{pixel}}>10^{7}$ for cryogenic receivers. Collapse models that require a displaced mass give at least $10^{6}$.
- **Proposed experiment.** Heralded single photons at 10 μm are either focused on one sensor of an array of existing single-photon calorimeters or spread over about $10^{4}$ of them. If the pixel coincides with the absorber of a sensor, the peak of the pulse energies out of focus is shifted by about $4\times10^{-4}$ relative to the focus. Purpose-built smaller absorbers would give up to a few $10^{-3}$.
- **Superluminal signalling.** If the shift exists, the same experiment with an entangled pair gives superluminal signalling: one party chooses how to measure its photon, and the other reads the choice from the mean energy of its pulses. A preferred frame is then required.

## Structure

1. Introduction  
2. Thought experiment: a photon on many paths  
3. How many bits a body can record  
4. Theorem: there is enough room in the body  
5. Conditions of the theorem and counting by paths  
6. Residual effect  
7. Counting by paths and existing data  
8. Experiments  
9. Superluminal signalling  
10. Discussion  

Statements and declarations follow the main text.

## Repository layout

```
heat_from_bit_en.tex   # English manuscript (LaTeX source)
heat_from_bit_en.pdf   # Compiled English PDF
heat_from_bit_ru.tex   # Russian manuscript (LaTeX source)
heat_from_bit_ru.pdf   # Compiled Russian PDF
refs.bib               # Shared bibliography
figures/               # TikZ figures, Russian (*_ru.tex) and English (*_en.tex)
build.ps1              # Windows build script (pdflatex + bibtex)
```

## Building the PDF

On macOS, build with [Tectonic](https://tectonic-typesetting.github.io/), which runs all passes and BibTeX itself:

```bash
tectonic heat_from_bit_en.tex
tectonic heat_from_bit_ru.tex
```

The Russian version is typeset in Avenir Next (a macOS system font) and needs XeTeX, i.e. Tectonic or `xelatex`. Under `pdflatex` it falls back to Comfortaa.

On Windows, with a TeX distribution that has `pdflatex` and `bibtex` (e.g. [TeX Live](https://www.tug.org/texlive/) or [MiKTeX](https://miktex.org/)):

```powershell
.\build.ps1
.\build.ps1 -Targets @("heat_from_bit_en")
```

Build artifacts (`.aux`, `.log`, `.bbl`, etc.) are listed in [`.gitignore`](.gitignore).

## Keywords

objective collapse · pointer basis · quantum coherence · branch entropy · Landauer's principle · thermodynamics of measurement · single-photon calorimeters · heat from bit

## License

The text of the manuscript is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
