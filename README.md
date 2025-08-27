## RWEsearch Hackathon – Healthcare Analytics Dashboard

Minimal, professional Streamlit app for exploring real‑world evidence on Medicare SynPUF claims. It builds inpatient readmission labels (30/60/90 days), engineers patient features, trains multiple models, and presents interactive analytics with a modern light theme.

### Highlights
- Light theme with teal/green accents, modern typography (Inter/Roboto)
- Top tab navigation; fast, presentation‑ready dashboard
- Upload or use local CSV paths (recommended for performance)
- Cleaned Inpatient/Outpatient summaries with filters and search
- Visual analytics: line/bar/pie charts via Altair
- ML training and evaluation (Logistic Regression, Random Forest, Gradient Boosting; optional XGBoost, optional TensorFlow)
- Model persistence to `CSV_rwe/saved_models/` and batch predictions with column validation and auto template

### Project structure
```
CSV_rwe/
  streamlit_app.py          # Streamlit UI (dashboard, navigation, charts, batch prediction)
  healthcare_pipeline.py    # Data processing, feature engineering, modeling, insights
  saved_models/             # Persisted models/scalers/results (.pkl/.h5)
  *.csv                     # SynPUF CSVs (local use recommended)
```

### Prerequisites
- Python 3.10+ recommended
- Install dependencies:
```
pip install streamlit pandas numpy scikit-learn seaborn matplotlib altair xgboost
# Optional (if you want deep learning):
pip install tensorflow
```

### Run the app
From the project root:
```
streamlit run CSV_rwe/streamlit_app.py
```

### Data sources
You can use either:
- Upload CSVs (smaller files), or
- Use local file paths (recommended for large CSVs)

Default file names (placed in `CSV_rwe/`):
- `DE1_0_2008_Beneficiary_Summary_File_Sample_1.csv`
- `DE1_0_2009_Beneficiary_Summary_File_Sample_1.csv`
- `DE1_0_2010_Beneficiary_Summary_File_Sample_1.csv`
- `DE1_0_2008_to_2010_Inpatient_Claims_Sample_1.csv`
- `DE1_0_2008_to_2010_Outpatient_Claims_Sample_1.csv`

### Navigation (top tabs)
- RWE Dashboard: KPI cards, filters (year, claim type, age), diagnosis search, interactive tables, Altair charts
- Upload & Prepare: Provide CSVs or local paths, then Build Dataset (caches pipeline objects)
- Data Overview: Metrics, sample features, readmission stats (after training)
- Train Models: Train classical models; optional deep learning if TensorFlow is available
- Model Performance: ROC curves and AUC per horizon
- Feature Importance: Random Forest top features per horizon
- Costs & Recommendations: Estimated savings and treatment recommendations
- Disease Progression: Prevalence by year and top comorbidities
- Patient Explorer: Inspect feature vectors by patient ID
- Model Management: View saved models; export performance summaries
- Batch Predictions: Upload CSV for predictions, validate columns, or generate sample data; download template
- Executive Report: Generate and download an executive summary

### Building the dataset
1) Go to “Upload & Prepare”
2) Choose Data Source (local paths by default)
3) Provide the five CSVs (beneficiaries 2008/2009/2010, inpatient, outpatient)
4) Click “Build Dataset”

This loads beneficiaries and claims, creates readmission labels (30/60/90 days) from inpatient admissions, and engineers patient and diagnosis features.

### Batch predictions
- The app lists required feature columns (from training) and offers a downloadable CSV template.
- You can preview and validate uploaded CSVs (missing/extra columns highlighted).
- Or generate sample data (rows/seed) matching the required feature schema and predict without uploading.

### Models and results
- Trained models, scalers, and results are saved under `CSV_rwe/saved_models/`.
- On load, the app tries to reuse existing results/models; if only models exist, you may need retraining to populate metrics.

### Tips
- Prefer “Use local file paths” for performance on large CSVs.
- If feature names appear empty in Batch Predictions, first “Build Dataset”, then ensure the selected target horizon matches your trained models.

### Troubleshooting
- Import errors: `pip install` the listed dependencies; TensorFlow/XGBoost are optional.
- Large files in Git: use Git LFS (`git lfs track "*.csv" "*.pkl" "*.h5"`) or attach datasets to a GitHub Release.
- Streamlit reruns: Navigation is via top tabs to minimize costly reruns; heavy steps are cached with `@st.cache_resource`.

### License
Add your preferred license here.


