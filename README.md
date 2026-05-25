# Plantar Pressure Distribution & Gait Loading Strategy Analysis

**Unsupervised Machine Learning on Biomedical Sensor Data**  
*By Doaa Ayman Fathy Ibrahim, DPT — Orthopedic Rehabilitation Specialist & Biomedical Data Integration*

---

## Overview

This project applies unsupervised machine learning and temporal feature engineering to analyze dynamic changes in plantar pressure distribution before and after a functional electrical stimulation (FES) rehabilitation program.

Data was sourced from the **PhysioNet Biomedical Database** — a benchmark international repository of complex physiologic signals.

---

## Dataset

| Property | Details |
|---|---|
| Source | PhysioNet Biomedical Database |
| Files | 235 consolidated clinical data files |
| Total Gait Cycles | 2,248 |
| Reference Study | Moriguchi et al. (2018), PLOS ONE |

---

## Methods

### 1. Unsupervised Clustering (K-Means)
Applied K-Means clustering to automatically classify all recorded foot strikes into 3 biomechanical categories:

| Cluster | Interpretation | Pre | Post |
|---|---|---|---|
| Cluster 1 | True functional gait cycles | 564 | 568 |
| Cluster 0 | Stationary / no weight loading | 272 | 360 |
| Cluster 2 | Transient artifacts / sensor noise | 285 | 199 |

### 2. Feature Engineering
- **Fore-to-Rear Pressure Ratio** — spatial weight distribution metric
- **Pressure-Time Integral (PTI)** — cumulative mechanical stress on plantar tissue

---

## Key Results

| Feature | Pre-Intervention | Post-Intervention | p-value |
|---|---|---|---|
| Rearfoot PTI (kPa·s) | 91.26 | 75.55 | < 0.001 |
| Fore-to-Rear Ratio | 0.32 | 0.34 | 0.109 |

✅ **17.2% reduction in Rearfoot PTI** post-FES rehabilitation (p < 0.001)

---

## Clinical Interpretation

The statistically significant reduction in Rearfoot PTI validates that FES of the Tibialis Anterior enhances neuromuscular control during the loading response phase, reducing cumulative hindfoot tissue stress and lowering the risk of chronic plantar fasciitis and heel pain.

---

## Tools & Technologies

- Python (Pandas, Matplotlib, Scikit-learn)
- K-Means Clustering
- Independent t-test (SciPy)
- PhysioNet Dataset
- AI-assisted implementation (Google Gemini)

---

## Files

```
├── modulation_of_planter_pressure_and_muscle_during_gait_.ipynb  # Analysis notebook
├── Gait_Analysis_Biomechanical_Report_V2.pdf                      # Full report
└── README.md
```

---

## References

1. Moriguchi M, et al. (2018). Modulation of plantar pressure and gastrocnemius activity during gait using electrical stimulation of the tibialis anterior in healthy adults. *PLOS ONE*, 13(5): e0195309.
2. Goldberger A, et al. (2000). PhysioBank, PhysioToolkit, and PhysioNet. *Circulation*, 101(23), e215–e220.

---

## About the Author

**Doaa Ayman Fathy Ibrahim, DPT**  
Orthopedic Rehabilitation Specialist | Belqas General Hospital, Egypt  
Bridging clinical physiotherapy with biomedical data science  
🔗 [LinkedIn](https://linkedin.com/in/doaa-ayman-5166531b2)
