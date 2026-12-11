# Metal-Directed Coordination Self-Assembly Cages and the Crystalline Sponge Method (Makoto Fujita)

- **Date:** 2026-12-12 01:15 (Asia/Shanghai)
- **Field:** Chemistry (Chemistry track)
- **Status:** Open — formal statement, NOT proved
- **License:** Apache-2.0

> Honesty note: "有望获奖 / promising for the prize" here is a topic-selection
> judgment based on public prominence and influence. It is **not a prediction of a
> Nobel Prize** and does not represent original research results. The cloud runtime
> has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to
> pass, and `sorry` in `Topic.lean` does not mean a proof is complete.

## 1. Research Background

Supramolecular chemistry traditionally builds structures through reversible,
non-covalent interactions rather than covalent bonds. In 1990, Makoto Fujita,
Jun Yazaki and Katsuyuki Ogura reported the macrocyclic polynuclear complex
`[(en)Pd(4,4'-bpy)]4(NO3)8`, a square with four Pd(II) atoms at its corners that
self-assembles in water and recognizes an organic guest in its cavity (J. Am.
Chem. Soc. 112, 5645–5647 (1990), DOI 10.1021/ja00170a042). This is one of the
earliest examples of **metal-directed (coordination) self-assembly**: directional
metal–ligand coordination bonds drive many simple components to spontaneously
form a defined, discrete polygon or polyhedron rather than a statistical mixture.

The principle was scaled from a 2D square to 3D containers:

- **M6L4 cage (1995):** Fujita, Oguro, Miyazawa, Oka, Yamaguchi and Ogura showed
  that ten components self-assemble into a nanometer-scale organic host framework
  (Nature 378, 469 (1995)). The {[Pd(en)]6L4}12+ cage encloses a hydrophobic
  cavity that binds neutral guests.
- **M24 hexahedral capsule (1999):** Takeda, Umemoto, Yamaguchi and Fujita
  assembled a nanometer-sized hexahedral coordination capsule from 24 components
  (Nature 398, 794–796 (1999)).
- **Crystalline sponge method (2013):** Inokuma, Yoshioka, Ariyoshi, Arai,
  Hitora, Takada, Matsunaga, Rissanen and Fujita used a porous coordination
  complex crystal that absorbs and orders non-crystallizing guests, allowing
  X-ray structure determination on the nanogram-to-microgram scale without
  growing a guest crystal (Nature 495, 461–466 (2013)).

Fujita's group also reported giant Archimedean polyhedra such as M24L48 and
M30L60, and used the confined cage space as a "molecular flask" for encapsulation,
shape-selective enclathration and confined reactions.

**Recognition (non-Nobel):** 2018 Wolf Prize in Chemistry (shared with Omar
Yaghi), 2019 Imperial Prize and Japan Academy Prize, 2020 Clarivate Citation
Laureate (Chemistry), 2023 Asahi Prize, Medal with Purple Ribbon. Fujita is a
Distinguished Professor at the University of Tokyo and the Institute for
Molecular Science (IMS).

## 2. Open Problem (Formal Statement)

The repository keeps a Lean 4 placeholder stub (`candidateStatement := True`). The
research-grade open questions are:

1. A predictive theory that, from metal–ligand coordination directionality and
   bond strengths, predicts the discrete cage stoichiometry (M_nL_m) and
   topology (square, tetrahedron, octahedron, Archimedean polyhedron) that
   thermodynamically self-assembles, rather than discovering it empirically.
2. Quantitative prediction of host–guest binding constants and selectivity in
   the confined cavity, including the role of hydrophobic effect, solvation and
   size/shape complementarity.
3. General design rules for functional porous complexes (crystalline sponges,
   confined-cage reactors, drug/guest carriers) that balance stability, porosity
   and guest exchange.

## 3. Expected Contribution

- A general, design-first framework for discrete coordination cages from first
   coordination principles, reducing empirical trial-and-error.
- Reliable computational prediction of host–guest binding for sensing, separation
   and confined synthesis.
- Rational, scalable routes to functional porous crystals and cage reactors.

## 4. Limitations and Risks

- **Neighboring prizes already awarded:** 2025 Chemistry (MOFs, Kitagawa/Robson/
  Yaghi, reticular/extended frameworks); 2016 Chemistry (molecular machines,
  Feringa/Stoddart/Tour); 1987 Chemistry (supramolecular chemistry,
  Cram/Lehn/Pedersen). The present topic overlaps these traditions; the discrete
  finite cage and crystalline-sponge application are distinct from extended
  MOF/COF networks, but committee overlap risk is real.
- Assembly pathways involve kinetic trapping; the thermodynamic target is not
   always reached, and scale-up to defect-free large cages remains difficult.
- The crystalline sponge method has sample-size and solvent-matching constraints
   and does not replace routine crystallography for all guests.
- This repository records a candidate topic only; it reports no original result.

## 5. References

1. Fujita M., Yazaki J., Ogura K. *Preparation of a macrocyclic polynuclear complex,
   [(en)Pd(4,4'-bpy)]4(NO3)8, which recognizes an organic molecule in aqueous media.*
   J. Am. Chem. Soc. **112**, 5645–5647 (1990). DOI: 10.1021/ja00170a042.
2. Fujita M., Oguro D., Miyazawa M., Oka H., Yamaguchi K., Ogura K. *Self-Assembly
   of Ten Molecules into Nanometer Sized Organic Host Framework.* Nature **378**, 469
   (1995).
3. Takeda N., Umemoto K., Yamaguchi K., Fujita M. *A Nanometre-Sized Hexahedral
   Coordination Capsule Assembled from 24 Components.* Nature **398**, 794–796 (1999).
4. Inokuma Y., Yoshioka S., Ariyoshi J., Arai T., Hitora Y., Takada K.,
   Matsunaga S., Rissanen K., Fujita M. *X-ray analysis on the nanogram to
   microgram scale using porous complexes (crystalline sponge method).* Nature
   **495**, 461–466 (2013).
5. The University of Tokyo. *Professor Makoto Fujita awarded 2018 Wolf Prize in
   Chemistry.* https://www.u-tokyo.ac.jp/focus/en/articles/a_00591.html
6. The Japan Academy. Imperial Prize / Japan Academy Prize summary, *Crystalline
   Sponge Method.* https://www.japan-acad.go.jp/pdf/youshi/109en/makoto_fujita.pdf
7. Institute for Molecular Science (IMS), Fujita group annual review (awards list).
   https://www.ims.ac.jp/about/publication/ann_rev_2023/2023fujita.pdf
8. Fujita Laboratory research page (self-assembly of molecular polyhedra).
   http://fujitalab.t.u-tokyo.ac.jp/research_e/3_index_detail.php

## 6. Repository Structure

```
.
├── README.md            # Chinese summary
├── README.en.md         # English summary (this file)
├── Topic.lean          # Lean 4 open-problem placeholder stub (sorry = open goal)
├── lakefile.toml       # Lake build config, lean_lib = NobelDaily
├── lean-toolchain      # leanprover/lean4:v4.37.0-rc1
├── .gitignore
└── CHANGELOG.md        # 0.1.0 initial bilingual entry
```

## 7. License

Apache-2.0. This repository is a topic-tracking and formalization scaffold; it does
not claim the cited research or any prize.
