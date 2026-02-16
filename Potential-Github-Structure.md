```bash
sepsis-model/
├─ README.md
├─ .gitignore
├─ environment.yml                 # or pixi/conda, but keep a single source of truth
├─ configs/                        # YAMLs that drive everything
│  ├─ cohort.yaml
│  ├─ preprocessing.yaml
│  ├─ clustering.yaml
│  └─ paths.yaml
├─ sql/
│  ├─ matviews/
│  │  ├─ 01_mv_first_icu_stay.sql
│  │  ├─ 02_mv_icd9_icu_cohort_data.sql
│  │  ├─ 03_mv_icd9_patients.sql
│  │  ├─ 04_mv_management_view_data.sql
│  │  ├─ 05_mv_measurements.sql
│  │  └─ 06_elihauxer_quan_from_cohort.sql
│  └─ OtherSQL/
├─ src/sepsis/                     # importable python package (logic lives here)
│  ├─ pipelines/                   # 01→.. orchestration that calls SQL or Py steps
│  ├─ features/                    # Elixhauser flags, SOFA, etc.
│  ├─ clustering/
│  │  └─ subgroup_discovery.R
│  ├─ eval/                        # metrics & plots
│  └─ utils/                       # io, logging, config loader
├─ models/                  
│  ├─ RNN.ipynb
│  └─ Random_forest.ipynb
├─ reports/
│  ├─ tables/                      # CSV/MD/LaTeX outputs (small)
│  └─ figures/                     # exported PNG/SVG (small)
├─ assets/                         # static images/templates used in docs
├─ scripts/
│  └─ export_cohort.sh             # psql \COPY → CSV/Parquet
├─ tests/
│  └─ test_mv_sql_smoke.py
└─ .github/
   ├─ workflows/ci.yml             # lint + nbstrip + unit tests
   ├─ PULL_REQUEST_TEMPLATE.md
   ├─ ISSUE_TEMPLATE.md
   └─ CODEOWNERS
```