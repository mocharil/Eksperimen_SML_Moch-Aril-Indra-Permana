# Eksperimen_SML_Moch-Aril-Indra-Permana

Kriteria 1 — Submission Membangun Sistem Machine Learning (Dicoding).

Eksperimen data untuk kasus klasifikasi keselamatan penumpang Titanic (`survived`),
mencakup data loading, EDA, dan preprocessing. Hasil preprocessing dipakai sebagai
input training model pada tahap berikutnya (repo `Membangun_model`).

## Struktur

```
Eksperimen_SML_Moch-Aril-Indra-Permana/
├── titanic_raw/
│   └── titanic_raw.csv
├── preprocessing/
│   ├── Eksperimen_Moch-Aril-Indra-Permana.ipynb
│   └── titanic_preprocessing/
│       ├── titanic_preprocessed.csv
│       ├── train.csv
│       └── test.csv
```

## Dataset

Titanic passenger dataset, sumber: `mwaskom/seaborn-data` (dataset publik yang sama
dipakai `seaborn.load_dataset("titanic")`).
