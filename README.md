# Heat from Bit: The Thermodynamic Price of Objective Collapse

**Author:** Oleg Ponfilenok · Independent researcher

In standard quantum mechanics there is no collapse: coherence goes into correlations with the environment, and the entropy of the whole does not grow. Objective collapse destroys quantum coherence and leaves a random outcome. The manuscript asks whether all of the entropy of coherence then always becomes thermodynamic entropy. If it did, a warm absorber would not have enough states to hold it, and the missing states could only appear together with additional heat, in violation of the first law. In the opposite scenario the entropy of coherence becomes thermodynamic only as far as the outcome is recorded in a carrier with free room, and no additional heat arises. The paper gives the arguments for each scenario, considers the scenario without heating more likely but not proven, and proposes an experiment that tells them apart.

| Language | Source | PDF | Notes |
|----------|--------|-----|-------|
| Russian | [`heat_from_bit_ru.tex`](heat_from_bit_ru.tex) | [`heat_from_bit_ru.pdf`](heat_from_bit_ru.pdf) | current version: 8 sections + Declarations |
| English | [`heat_from_bit_en.tex`](heat_from_bit_en.tex) | [`heat_from_bit_en.pdf`](heat_from_bit_en.pdf) | previous version (tag `heating-hypothesis`); being brought into line with the Russian text |

The earlier version of the paper, which predicted additional heating of $kT\ln 2$ per bit of destroyed coherence, is kept under the git tag `heating-hypothesis` in both languages.

## Summary

- **Question:** does all of the coherence in the pointer basis, destroyed by objective collapse, always turn into classical bits? Without collapse, the 10 bits of a measured ten-qubit register are the entropy of a subsystem only; with objective collapse they are real randomness.
- **Thought experiment:** a 10 μm photon (1440 K in temperature units) is spread by a defocused lens over 196,000 pixels of a microbolometer array at 300 K. Its coherence is 17.6 bits, while its energy opens only about 7 bits of new states in the array. The same array is used in the proposed test.
- **Scenario with heating (the Heat from Bit hypothesis):** all of the entropy of coherence becomes thermodynamic entropy, and heat is needed for the bits that do not fit into the carrier: $Q=\max(E_\gamma, kT\ln N)$. For 196,000 pixels the array would receive 3660 K per photon instead of 1440 K, 2.5 times more; for two paths or for a qubit there is no extra heat. A stronger claim, in which every bit is paid on top of the photon energy, is excluded by existing radiometry and is not considered.
- **Scenario without heating:** the entropy of coherence becomes thermodynamic only as far as the outcome is recorded in a carrier with free room. A qubit remains after measurement and stores its own bit. An absorbed photon disappears, and a warm body is full: the only room is opened by the photon energy, $E/T$, that is $E/(kT\ln 2)$ bits, and it is taken by thermal motion whatever the number of paths. The rest of the coherence disappears together with the branches, and there is no additional heat.
- **Arguments:** additional heat could arise only in the act of collapse itself, which is not unitary; this holds for both scenarios. For the scenario without heating: a recorded bit has a carrier, the choice of a branch does not change the energy of the body, a record can dissolve in heat at no cost, and the scenario with heating requires a preferred frame. For the scenario with heating, paths separated by a macroscopic distance lead to different states of the world, and the randomness created must remain somewhere. The paper considers the scenario without heating more likely but not proven.
- **Existing data:** by our estimate, calorimetry and radiometry exclude the scenario with heating for alternatives separated by no more than a few wavelengths (self-heating of bodies in equilibrium; calibration of a room-temperature pyroelectric detector with a 1200 K blackbody against lasers at PTB; Coblentz's 1916 measurement of the Stefan–Boltzmann constant). The case of sites separated by many wavelengths remains open.
- **Proposed test:** light from an unresolved thermal source (a cavity blackbody behind a pinhole, about 500 K) is defocused over up to 200,000 pixels of an uncooled microbolometer array, and the heating of the pixels is summed. Each pixel is a separate room-temperature calorimeter, so the absorption sites are distinguishable by construction. The scenario with heating predicts that the sum grows above a few tens of pixels (+90% at 4096 pixels in the 8–14 μm band); the second predicts no change. Averaged over the band, the excess reaches 179% at 196,000 pixels. The setup uses standard equipment of thermal-imager test benches.
- **Possible outcomes:** growth of the sum would mean both that collapse is objective and that all of the entropy of coherence between separate receivers becomes thermodynamic. No growth, which the paper considers more likely, would mean either that there is no objective collapse or that not all of the entropy of coherence becomes thermodynamic. The test is still worth doing: the equipment is already in laboratories, and for separate receivers the scenario with heating has not been tested.
- **Superluminal link:** if the scenario with heating is true, it leads to superluminal signalling with a pair of photons entangled in transverse momentum. One photon, near 10 μm, goes to the microbolometer array; the other is absorbed either in the image plane of the crystal (position) or in the focal plane of a lens (momentum). The choice of the plane changes the heat on the array, though not the photon counts. The order of the two acts is defined in the rest frame of the cosmic microwave background, as in the Collapse Threshold paper. Under the scenario without heating there is no such link.

## Structure

1. Introduction  
2. Thought experiment: a photon on many paths  
3. How many bits a body can record  
4. Arguments for and against additional heat  
5. What the data already exclude  
6. Experiment: defocus on a microbolometer array  
7. Superluminal link: an experiment with an entangled pair  
8. Discussion  

Statements and Declarations follow the main text.

## Repository layout

```
heat_from_bit_en.tex   # English manuscript (LaTeX source)
heat_from_bit_en.pdf   # Compiled English PDF
heat_from_bit_ru.tex   # Russian manuscript (LaTeX source)
heat_from_bit_ru.pdf   # Compiled Russian PDF
refs.bib               # Shared bibliography
figures/               # TikZ figures of the Russian version (bit budget, heat versus number of pixels, setup)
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
