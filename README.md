# Heat from Bit: The Thermodynamic Price of Objective Collapse

**Author:** Oleg Ponfilenok · Independent researcher

The manuscript asks whether the quantum coherence destroyed by **objective collapse** becomes thermodynamic entropy. If it did, a warm absorber would not have enough states to hold it, and the missing states could only appear together with additional heat, in violation of the first law. We argue that this does not happen: coherence is not entropy but uncertainty between the branches of a superposition; it disappears together with the branches, the entropy of the absorber grows by $E/T$ whatever the number of paths, and no additional heat arises.

| Language | Source | PDF | Notes |
|----------|--------|-----|-------|
| Russian | [`heat_from_bit_ru.tex`](heat_from_bit_ru.tex) | [`heat_from_bit_ru.pdf`](heat_from_bit_ru.pdf) | current version: 7 sections + Declarations |
| English | [`heat_from_bit_en.tex`](heat_from_bit_en.tex) | [`heat_from_bit_en.pdf`](heat_from_bit_en.pdf) | previous version (tag `heating-hypothesis`); being brought into line with the Russian text |

The earlier version of the paper, which predicted additional heating of $kT\ln 2$ per bit of destroyed coherence, is kept under the git tag `heating-hypothesis` in both languages.

## Summary

- **Question:** does coherence in the pointer basis, destroyed by objective collapse, turn into classical bits?
- **Thought experiment:** a 10 μm photon (1440 K in temperature units) is split into 4096 paths ending on one plate at 300 K. Its coherence is 12 bits, while its energy opens only about 7 bits of new states in the plate.
- **First scenario (the Heat from Bit hypothesis):** all coherence becomes classical entropy, so additional heat is required. Two variants are considered: the weak one pays only for the bits that do not fit, $Q=\max(E_\gamma, kT\ln N)$, and the strong one pays for every bit on top of the photon energy, $Q=E_\gamma+kT\ln N$. For 4096 paths they predict 73% and 173% of extra heating.
- **Second scenario:** coherence does not turn into entropy. It is uncertainty between branches and disappears together with them. All branches have the same entropy: in each the absorber has received the energy $E$ and its entropy has grown by $E/T$, that is $E/(kT\ln 2)$ bits, and the absorber cannot distinguish more than that. There is no additional heat.
- **Position of the paper:** the second scenario holds. Heat could arise only in the act of collapse itself; every bit that is really created has a carrier; the choice of a branch does not change the energy of the body; a record can dissolve in heat at no cost.
- **Existing data:** by our estimate, calorimetry and radiometry already exclude the first scenario for microscopic alternatives (which electron absorbed the photon).
- **Proposed test:** thermal light at 10 μm in a single spatial mode, split into 1, 2, 64 and 4096 spots on one plate at 300 K. We expect no excess heating.

## Structure

1. Introduction  
2. Thought experiment: a photon on many paths  
3. How many bits a body can record  
4. Why there is no additional heat  
5. What the data already exclude  
6. Experiment with many paths  
7. Discussion  

Statements and Declarations follow the main text.

## Repository layout

```
heat_from_bit_en.tex   # English manuscript (LaTeX source)
heat_from_bit_en.pdf   # Compiled English PDF
heat_from_bit_ru.tex   # Russian manuscript (LaTeX source)
heat_from_bit_ru.pdf   # Compiled Russian PDF
refs.bib               # Shared bibliography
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

objective collapse · pointer basis · quantum coherence · Landauer's principle · Shannon limit · heat from bit

## License

The text of the manuscript is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
