# 🧪 Drug-Likeness & Kinase Inhibitor Analysis of Approved Cancer Drugs

This project analyzes **approved tumor-focused cancer drugs** from the DrugBank database, focusing on:

- **Drug-likeness filtering** (Lipinski, Veber, Ghose, Egan, Muegge rules)
- **Descriptor calculation** (MW, logP, HBD, HBA, TPSA, RotB, Rings, Heavy Atoms)
- **Kinase inhibitor potency analysis** (EGFR, VEGFR, CDK4, PI3K)
- **Structure standardization & duplicate removal**
- **DOI retrieval** via Crossref API
- **PCA & clustering** of molecular descriptors
- **Visualizations** (histograms, heatmaps, boxplots, correlation matrix)


## 📁 Files Generated

| File | Description |
|------|-------------|
| `approved_cancer_drugs_raw.csv` | All approved cancer drugs (478) |
| `approved_cancer_drugs_inchikey.xlsx` | Drugs with InChIKey |
| `approved_cancer_drugs_smiles.xlsx` | Drugs with SMILES |
| `unique_smiles.txt` | Canonical unique SMILES (204) |
| `approved_cancer_drugs_descriptors.xlsx` | Calculated molecular descriptors |
| `molecules.csv` / `molecules.smi` | Molecule IDs + SMILES for external tools |
| `drug_doi_corrected.xlsx` | DOIs retrieved for each drug |


## 📊 Key Results

### Drug-Likeness Filters (204 small molecules)

| Filter | Compliant |
|--------|------------|
| Lipinski | 132 (64.7%) |
| Veber | 169 (82.8%) |
| Ghose | 68 (33.3%) |
| Egan | 158 (77.5%) |
| Muegge | 112 (54.9%) |

### Kinase Inhibition Potency (pIC50)

| Target | Mean ± Std | Strong (>7.0) |
|--------|-----------|----------------|
| EGFR | 5.33 ± 0.76 | 6 |
| VEGFR | 5.88 ± 0.78 | 12 |
| CDK4 | 5.62 ± 0.75 | 4 |
| PI3K | 6.29 ± 0.77 | 32 |

### Correlation Between Targets
- PI3K and CDK4 show the highest correlation (0.87)
- All targets are moderately to strongly correlated (0.65–0.87)


## 🛠️ Requirements

Install dependencies:

```bash
pip install rdkit pandas numpy requests openpyxl matplotlib seaborn scikit-learn
```


## 🚀 How to Run

1. Place your DrugBank XML file at: `C:\DrugBank\full database.xml`
2. Run the notebook cells sequentially
3. Output files will be saved in the working directory


## 📌 Notes

- Only **approved** drugs with tumor-related indications (cancer, neoplasm, leukemia, etc.) are included
- Biologics and large molecules (heavy atoms > 100) are filtered out
- SMILES strings are **canonicalized** to remove duplicates
- DOI fetching uses **Crossref API** with rate limiting (1s per 10 requests)


## 📈 Sample Visualizations

- Histograms of molecular weight by Lipinski compliance
- PCA and clustering of descriptors
- Heatmap of predicted pIC50 values across 4 kinase targets
- Boxplots of activity distribution by target


## 🤝 Acknowledgments

- Data from [DrugBank](https://go.drugbank.com/)
- Cheminformatics with [RDKit](https://www.rdkit.org/)
- API: [Crossref](https://www.crossref.org/)

