# 🚬 Policy Over Pill

> **Does fighting tobacco with policy beat treating it with pills?**
> A data mining study on how smoking habits, tobacco control policies, and economic factors group countries by health outcomes, and what changed between **2008 and 2018**.

📄 **Full report:** [`Project Report-PolicyOverPill.pdf`](./Project%20Report-PolicyOverPill.pdf)

---
## 📑 Table of Contents
<details>
<summary>👉 Click to expand table of contents</summary>

- [🌍 The Question](#-the-question)
- [💡 Why It Matters](#-why-it-matters)
- [📂 Repository Structure](#-repository-structure)
- [📊 Data Sources](#-data-sources)
- [🧹 Data Preprocessing](#-data-preprocessing)
- [🛠️ Methodology](#%EF%B8%8F-methodology)
  - [🔧 Feature Engineering](#-feature-engineering)
  - [⚙️ Clustering](#%EF%B8%8F-clustering)
  - [📐 Evaluation](#-evaluation)
- [🏷️ The Three Clusters](#%EF%B8%8F-the-three-clusters)
- [🔑 Key Findings](#-key-findings)
- [🎯 Conclusion](#-conclusion)
- [🚀 Getting Started](#-getting-started)
- [🧗 Challenges We Faced](#-challenges-we-faced)
- [👥 Authors](#-authors)
- [📜 License](#-license)
</details>

---
## 🌍 The Question

> *How do smoking habits and tobacco-related policies group countries into different health categories — and how do changes in these factors over time help countries improve life expectancy?*

---

## 💡 Why It Matters

- 💀 Tobacco kills **over 7 million people each year** (WHO).
- 🌏 **80%** of the world's 1.3 billion tobacco users live in low- and middle-income countries.
- 📊 Countries with similar smoking rates often have very different outcomes — **one-size-fits-all doesn't work**.
- ⏳ Tracking change *over time* turns static data into a roadmap for improvement.

---

## 📂 Repository Structure

| 📁 / 📄 | What's inside |
|---|---|
| 📁 `data/` | Raw and merged input datasets |
| 📁 `images/` | Output plots and figures |
| 📁 `outpu_data/` | Final labeled datasets and result tables |
| 📓 `policy_over_pills.ipynb` | Main Jupyter notebook (all the code lives here) |
| 📄 `Project Report-PolicyOverPill.pdf` | Full presentation and findings |
| 📜 `LICENSE` | License info |
| 📄 `README.md` | You are here 👋 |

---

## 📊 Data Sources

<details>
<summary>👉 Click to expand data sources</summary>

| Dataset | Source |
|---|---|
| 🚬 WHO Tobacco & Smoking Data (2008–2018) | [Kaggle — WHO Data](https://www.kaggle.com/datasets/ozgurdogan646/who) |
| ❤️ Life Expectancy | [Our World in Data](https://ourworldindata.org/grapher/life-expectancy?tab=table) |
| 💰 GDP per Capita | [Maddison Project Database](https://ourworldindata.org/grapher/gdp-per-capita-maddison-project-database?tab=table) |
| ⚠️ Deaths by Risk Factor | [IHME GBD Results](https://vizhub.healthdata.org/gbd-results/) / [OWID](https://ourworldindata.org/grapher/number-of-deaths-by-risk-factor?tab=table&time=2018) |
| 👥 Population | [Our World in Data](https://ourworldindata.org/grapher/population-with-un-projections?overlay=download-data) |

</details>

---

## 🧹 Data Preprocessing

- ✅ Merged WHO + GDP + life expectancy + deaths + population data
- ✅ Built **two CSVs** — one for **2008**, one for **2018**
- ✅ Kept only countries present in **both** years (121 → final comparable set)
- ✅ Dropped empty columns and mostly-empty rows
- ✅ Converted cigarette prices to **USD** using historical exchange rates
- ✅ Binary-encoded policy variables (warnings, treatment access)

---

## 🛠️ Methodology

```
Raw Data → Feature Engineering → Scaling → K-Means (k=3) → Cluster Shift Analysis
```

### 🔧 Feature Engineering
- 📈 Built `GDP_per_capita` and `log(GDP per capita)`
- 🧮 Encoded policy variables to numeric scales
- 🎯 Compressed 3 behavioural indicators (Cigarette / Tobacco Smoking / Tobacco Use) into **one PCA component**
- 💵 Kept `DeathsBySmoking` and `MostSoldBrandCigarettePriceInUSD` as direct inputs

### ⚙️ Clustering
- Standardized features (scaler fit on **2008**)
- Chose **k = 3** for interpretability and cross-year comparison
- Applied the **same** scaler + model to 2018 → comparable cluster definitions over time

### 📐 Evaluation
- 📊 **ANOVA** — life expectancy differences across clusters (p < 0.05 ✅)
- 🔄 **Cluster shift analysis** — Improved / No Change / Regressed
- 📉 **Feature change comparison** — what actually drove the shifts

---

## 🏷️ The Three Clusters

| Cluster | Profile | 💸 GDP | 🚬 Smoking | 📜 Policy | ❤️ Life Expectancy |
|---|---|---|---|---|---|
| **0** | High-income / High-policy | High | Moderate | Strong | **High** |
| **1** | Low-income / Weak-policy | Low | Variable | Weak | Low |
| **2** | Middle-income / Moderate-policy | Mid | Mid | Moderate | Mid–Low |

---

## 🔑 Key Findings

<details>
<summary>📉 <b>Smoking is declining — but unevenly</b></summary>

Global cigarette smoking fell from **24.5% → 19.7%** (2008→2018), but high-income countries drove most of the progress.
</details>

<details>
<summary>💰 <b>Price matters — where it's already high</b></summary>

New Zealand (+114%), Australia (+64%), Norway doubled cigarette prices. Bangladesh, Pakistan, Myanmar barely moved — packs stayed under **$1**.
</details>

<details>
<summary>🧬 <b>GDP > Treatment Access</b></summary>

GDP per capita is the strongest predictor of life expectancy (**r ≈ +0.65**). Treatment-in-facilities matters far less (**r ≈ +0.3**).
</details>

<details>
<summary>⚠️ <b>Warnings alone don't fix it</b></summary>

France kept ~31% smoking *with* warnings. Japan dropped from 27% → 21% *without* them. Context matters.
</details>

<details>
<summary>🌏 <b>Cigarettes ≠ Tobacco</b></summary>

Myanmar's cigarette use fell, but total tobacco use stayed **above 45%** — chewing/smokeless forms hide the burden.
</details>

<details>
<summary>🗺️ <b>Cluster transitions (2008 → 2018)</b></summary>

- ✅ **~13 countries improved** (East/Southeast Asia, Brazil)
- ❌ **~25 regressed** (parts of Africa, Asia, Latin America)
- ⏸️ **~50+ no change** (wealthier regions stayed stable)
</details>

---

## 🎯 Conclusion

> **Policy-driven prevention outperforms reactive treatment for long-term health gains.**

- 🏛️ Strong tobacco control (warnings + price) → lower smoking + longer lives
- 💊 Heavy investment in treatment *without* prevention → weaker gains
- 🌐 Tobacco control appears to have **a greater long-term effect than reactive healthcare spending**

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/<your-username>/policy-over-pill.git
cd policy-over-pill

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn plotly

# Launch the notebook
jupyter notebook policy_over_pills.ipynb
```

---

## 🧗 Challenges We Faced

| Challenge | How we solved it |
|---|---|
| Picking behavior indicators | PCA over smoking + tobacco use + prevalence |
| Comparing 2008 vs 2018 | Standardized and aligned data, fit scaler on 2008 only |
| Overly broad question | Narrowed scope to clustering + life expectancy |
| Currency differences | Converted all prices to USD via historical exchange rates |
| Feature overload | Selected core variables guided by domain research |

---

## 👥 Authors
- 👩‍💻 [Ramiza Maliha](https://www.linkedin.com/in/rami1423/)
- 👩‍💻 [Mahira Jalisha](https://www.linkedin.com/in/mahira-jalisha/)

---

## 📜 License

See [`LICENSE`](./LICENSE) for details.

---

⭐ *If you found this useful, give the repo a star!*
