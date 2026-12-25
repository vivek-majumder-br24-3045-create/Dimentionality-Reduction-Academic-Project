# Uncovering Academic Profiles via Dimensionality Reduction

### 👥 Team: Neural Nexus
1. **Ranit Ghosh**
2. **Rittik Das**
3. **Soumyadeep Das**
4. **Vivek Majumder**

---

## 📌 Project Overview
Grade averages hide trade-offs between subjects. This unsupervised project compresses the grades of 100 students in eight subjects (math, science, cs, band, english, history, spanish, physed) into a few dimensions, to support data-driven academic advising.

**Methods:** PCA with varimax rotation, t-SNE, Isomap, k-means and Ward clustering.

---

## 📂 Project Structure

```
Academic-Profiles-Dimensionality-Reduction/
│
├── data/
│   └── student_grades.csv         <- 100 students x 8 subjects + ID
├── outputs/                       <- Created by the notebook (not committed)
│   └── student_profiles.csv
├── academic_profiles.ipynb        <- Executed notebook: EDA, PCA, t-SNE, clustering, advising
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Environment Setup & Execution

```powershell
# 1. Create the virtual environment
python -m venv .venv

# 2. Activate it (Windows PowerShell)
.\.venv\Scripts\Activate.ps1

# 3. Upgrade packaging tools
python -m pip install --upgrade pip setuptools wheel

# 4. Install project dependencies
python -m pip install -r requirements.txt

# 5. Open the notebook, then run all cells
jupyter notebook academic_profiles.ipynb
```

On macOS or Linux, activate with `source .venv/bin/activate`.

---

## 📊 Key Results

### PCA
| Component (rotated) | Meaning |
|---------------------|---------|
| RC1 | STEM |
| RC2 | Band and physical education |
| RC3 | Humanities and languages |

Three components explain **96.0%** of the variance. Parallel analysis supports two (87.8%); the third is kept because it captures the STEM versus humanities trade-off.

### Comparison of 2D maps
| Method | Trustworthiness | 10-neighbour overlap |
|--------|-----------------|----------------------|
| PCA | 0.975 | 0.749 |
| Isomap | 0.977 | 0.734 |
| t-SNE (perplexity 50) | 0.979 | 0.753 |

### Profiles (k-means, k = 3)
| Profile | Students | Mean grade |
|---------|----------|------------|
| Higher achievers | 9 | 83.3 |
| Middle group, leaning to humanities | 45 | 66.6 |
| Lower STEM and humanities | 46 | 50.8 |

Silhouette 0.396, agreement with Ward (ARI) 0.963, bootstrap stability (ARI) 0.883.

---

## 🔍 Key Insights
- Band and physed are almost independent of academic subjects.
- 9 students are clearly STEM-leaning and 4 humanities-leaning.
- t-SNE is only marginally better than PCA here, so PCA is preferred for explaining results.

## ⚠️ Limitations
- Small dataset with one set of grades; clusters simplify a continuum.
- Advising flags are relative to this group and need educator review.

## 🚀 Future Work
UMAP, multiple terms of data, Gaussian mixture models and validation with academic advisors.
