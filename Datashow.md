flowchart TD
    A[Clinician logs in] --> B[Create New Case / Select Patient]
    B --> C[Enter Pre-op Predictors<br/>(Mallampati, TMD/DTM, Neck Circ., BMI, STOP-BANG, Al-Ganzouri)]
    C --> D[Client-side Validation<br/>(ranges, required, units)]
    D --> E[POST /cases & /scores<br/>Backend validation + sanitize]
    E --> F[(Database: patients, scores, procedures)]
    F --> G[Compute Risk Scores<br/>(Al-Ganzouri, DII)]
    G --> H{Real-time Feedback?}
    H -->|Yes| I[Return risk flags & explanations to UI]
    H -->|No| J[Store raw inputs only]
    I --> K[Clinician proceeds with airway]
    J --> K[Clinician proceeds with airway]
    K --> L[Record Outcome<br/>(Cormack-Lehane grade, attempts, adjuncts, complications)]
    L --> F
    F --> M[Analytics Job: Descriptives, Correlations, Logistic Regression, ROC]
    M --> N[Dashboards: distributions, heatmaps, ROC, calibration]
    N --> O[Export CSV/PDF Report]
    N --> P[Alerts / Quality audit signals]
