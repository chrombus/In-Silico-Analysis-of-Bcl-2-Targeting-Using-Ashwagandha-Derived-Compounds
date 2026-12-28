# In Silico Analysis of Bcl-2 Targeting Using Ashwagandha-Derived Compounds

**Repository:** `Bcl2-miR24-Ashwagandha-Drug-Discovery`  
**Project type:** Computational drug-discovery / molecular-docking study

## Project overview

This project explores the predicted interaction of five Ashwagandha-derived compounds with the anti-apoptotic protein Bcl-2. The study combines molecular docking with in-silico drug-likeness and ADMET assessment to compare the compounds as potential Bcl-2-binding candidates.

The work is computational. Docking scores and predicted ADMET properties are preliminary results and do not establish biological activity, therapeutic efficacy, or clinical suitability. Experimental validation is required.

## Biological background

Bcl-2 is an anti-apoptotic protein involved in the regulation of programmed cell death. The project was motivated by literature concerning Bcl-2, miR-24, apoptosis, and cancer. The exact biological relationship and any proposed Bcl-2/miR-24 complex should be interpreted in the context of the cited primary literature.

## Compounds investigated

Five compounds derived from or associated with Ashwagandha were selected:

- Coagulin A
- Withaferin A
- Withanolide A
- Withasomniferol D
- β-Amyrin

## Computational workflow

1. **Literature review:** Reviewed background literature relating to Bcl-2, miR-24, apoptosis, and cancer.
2. **Ligand preparation:** Retrieved compound structures from PubChem and converted ligand files to PDBQT format using Open Babel.
3. **Molecular docking:** Performed docking against Bcl-2 using AutoDock Vina. Each ligand was docked in 10 runs with exhaustiveness set to 10.
4. **Drug-likeness and ADMET:** Evaluated drug-likeness using Lipinski's Rule of Five and Veber criteria, and assessed predicted ADMET properties using pkCSM.
5. **Comparison:** Compared the predicted docking affinities across the five compounds.

## Docking results

| Compound | Reported docking affinity (kcal/mol) |
|---|---:|
| Coagulin A | -8.3 |
| Withaferin A | -9.2 |
| Withanolide A | -8.8 |
| Withasomniferol D | -8.6 |
| β-Amyrin | -7.4 |

More negative docking scores indicate more favourable predicted binding within the scoring model. Withaferin A had the most favourable reported score (-9.2 kcal/mol), followed by Withanolide A (-8.8 kcal/mol) and Withasomniferol D (-8.6 kcal/mol).

## Repository structure

```text
Bcl2-miR24-Ashwagandha-Drug-Discovery/
├── README.md
├── Background/
│   └── README.md
├── Ligand-Preparation/
│   └── README.md
├── Molecular-Docking/
│   └── README.md
├── ADMET-Analysis/
│   └── README.md
├── Results/
│   ├── README.md
│   └── docking_scores.csv
└── References/
    └── README.md
```

## Reproducibility and files

This repository currently provides project documentation and the reported docking-score summary. Original ligand files, receptor structures, docking configuration files, Vina output logs, interaction diagrams, pkCSM output tables, and analysis scripts have not been included because they have not yet been supplied.

Add the original files to the corresponding folders before presenting the repository as a fully reproducible workflow. Do not upload sensitive, licensed, or unpublished material unless you have permission.

## Limitations

- Docking scores are predictions, not measured binding energies.
- Docking alone cannot demonstrate inhibition of Bcl-2 or establish an effect on the Bcl-2/miR-24 relationship.
- ADMET predictions are computational estimates and require experimental confirmation.
- Further validation, such as biochemical binding assays and relevant cell-based experiments, would be needed to assess biological significance.

## Tools reported

- PubChem — compound structure retrieval
- Open Babel — ligand file conversion
- AutoDock Vina — molecular docking
- pkCSM — predicted ADMET assessment
- Lipinski's Rule of Five and Veber criteria — drug-likeness evaluation

## References

See [`References/README.md`](References/README.md). Add the complete bibliographic details and DOI/URLs for the papers and databases actually used in the project.
