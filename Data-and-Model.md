# Data and Models

This page outlines how the data and pretrained model files are structured, and how to use them with SpliceRead.

---

## 📦 Zenodo Archive

All data and pretrained models can be downloaded from:

**DOI:** [https://doi.org/10.5281/zenodo.15538290](https://doi.org/10.5281/zenodo.1553829xyt0)

Download and extract `ASPECT_Files.zip` to obtain:

* `data/` (formatted for input to the pipeline)
* `models/` (contains usable pretrained files)

---

## 📁 Data Structure
```
data/
└── balanced_binary_datasets/
    ├── alt_three_vs_alt_five/
    │   ├── train.csv
    │   ├── dev.csv
    │   └── test.csv
    ├── cassette_vs_alt_five/
    │   ├── train.csv
    │   ├── dev.csv
    │   └── test.csv
    ├── cassette_vs_alt_three/
    │   ├── train.csv
    │   ├── dev.csv
    │   └── test.csv
    ├── constitutive_vs_alt_five/
    │   ├── train.csv
    │   ├── dev.csv
    │   └── test.csv
    ├── constitutive_vs_alt_three/
    │   ├── train.csv
    │   ├── dev.csv
    │   └── test.csv
    ├── constitutive_vs_cassette/
    │   ├── train.csv
    │   ├── dev.csv
    │   └── test.csv
    └── cassette_alt_three_alt_five/
        ├── train.csv
        ├── dev.csv
        └── test.csv

models/
├── binary_models/
│   ├── DB2_alt_three_vs_alt_five/
│   │   └── best_model/
│   ├── DB2_cassette_vs_alt_five/
│   │   └── best_model/
│   ├── DB2_cassette_vs_alt_three/
│   │   └── best_model/
│   ├── DB2_constitutive_vs_alt_five/
│   │   └── best_model/
│   ├── DB2_constitutive_vs_alt_three/
│   │   └── best_model/
│   └── DB2_constitutive_vs_cassette/
│       └── best_model/
└── three_class_models/
    └── DB2_balanced_three_class_from_multiclass/
        └── best_model/
```
## 🛠️ Notes

* All `.txt` files should be plain text with only nucleotide characters (`A`, `C`, `G`, `T`).
* Sequence length should be exactly 1024 characters.
* Do not place unrelated files.
