# BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator

*Xiaopeng Li, Minghang Zhao\*, Shisheng Zhong, Junfu Li, Song Fu, Zhiqi Yan*  
*Harbin Institute of Technology and Civil Aviation University of China*

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.energy.2024.134030-blue)](https://doi.org/10.1016/j.energy.2024.134030)
[![Free PDF](https://img.shields.io/badge/PDF-Accepted_Manuscript-brightgreen)](https://zhao62.github.io/BMSFormer/BMSFormer-Battery-SOH-Estimation-Li-2024.pdf)
[![Project Page](https://img.shields.io/badge/Website-Project_Page-informational)](https://zhao62.github.io/BMSFormer/)
[![Journal](https://img.shields.io/badge/Energy_(Elsevier)-2024-orange)](https://doi.org/10.1016/j.energy.2024.134030)

---

### 📄 Free Full-Text Access (Open-Access Accepted Manuscript)

* **Download Free PDF:** **[BMSFormer-Battery-SOH-Estimation-Li-2024.pdf](https://zhao62.github.io/BMSFormer/BMSFormer-Battery-SOH-Estimation-Li-2024.pdf)**
* **Publisher Version (Version of Record):** [ScienceDirect (Elsevier)](https://doi.org/10.1016/j.energy.2024.134030)

> *Copyright & License Notice: This is the author's accepted manuscript of an article published in Energy, Vol. 313, 134030 (2024), available online at https://doi.org/10.1016/j.energy.2024.134030. Shared for non-commercial personal academic access under a [CC BY-NC-ND](https://creativecommons.org/licenses/by-nc-nd/4.0/) license.*

> **Code & Data Availability Statement:** Source code is not publicly hosted in this repository. All evaluations in the paper are conducted on three widely used public lithium-ion battery aging datasets (**Oxford**, **NASA**, and **CALCE**). This page provides the freely accessible Accepted Manuscript and methodological overview for academic reference.

---

## 🔍 Research Problem: Accuracy–Efficiency–Stability Trade-off in BMS

Accurate online **State-of-Health (SOH)** estimation is essential for safe **Battery Management Systems (BMS)** in electric vehicles, aviation, and portable electronics. However, deploying Transformer-based deep models onto resource-constrained embedded BMS devices faces three practical bottlenecks:
* **Computational Complexity:** Standard Softmax self-attention scales quadratically with sequence length (`O(N²)`), creating heavy memory and latency overhead.
* **Weakly Correlated Health Indicators:** Using numerous weakly correlated or full-cycle indicators degrades estimation precision and increases sensing burden in partial-charging real-world scenarios.
* **Hyperparameter Sensitivity:** Many deep models rely heavily on brittle hyperparameter tuning, limiting reliable cross-chemistry deployment.

<p align="center">
  <img src="fig3.png" alt="Fig. 3. Progressive window shrinking strategy for health indicator extraction" width="75%">
</p>
<p align="center">
  <em>Fig. 3. Progressive window-shrinking extraction of a strongly correlated single Health Indicator (HI) within high-frequency intermediate SOC segments.</em>
</p>

---

## 🧠 Methodology Overview (BMSFormer)

<p align="center">
  <img src="fig4.png" alt="Fig. 4. Framework of BMSFormer" width="90%">
</p>
<p align="center">
  <em>Fig. 4. Overall framework of BMSFormer: (a) LGFA module, (b) BMSFormer block, (c) DSConv-L module, and (d) core structure.</em>
</p>

1. **Progressive High-Correlation Single HI Extraction:** Targeting high-frequency intermediate SOC intervals during daily charging/discharging, a coarse-to-fine window-shrinking search identifies a single strongly correlated Health Indicator (constant-current charging/discharging time) across distinct battery chemistries.
2. **Local-Global Fusion Attention (LGFA):** By replacing exponential Softmax similarity with a ReLU-based linear attention formulation combined with small-kernel depthwise separable convolution (`DSConv-S`), LGFA captures both short-term fluctuations and long-term degradation dependencies while reducing complexity from `O(N²)` to linear **`O(N)`**.
3. **Multi-Scale Depthwise Separable Convolutions (`DSConv-S` & `DSConv-L`):** Complementary small-kernel (`1×3`) and large-kernel (`1×31`) depthwise separable convolutions fuse multi-scale and multi-channel features with substantially fewer parameters and lower storage overhead than standard convolutions.

---

## 🌐 Key Findings & Cross-Disciplinary Relevance

In the paper, BMSFormer is evaluated across three public battery datasets with distinct chemistries and aging protocols (**Oxford** NCO-LCO pouch cells, **NASA** NCA 18650 cylindrical cells, and **CALCE** LCO prismatic cells) using early-cycle training splits and exhaustive hyperparameter grids.

Qualitative Takeaways (see full paper for detailed experiments & complexity analyses):
* **Lightweight Embedded Feasibility:** Linear-complexity ReLU attention paired with depthwise separable convolutions maintains compact model storage and low computational overhead across expanding network widths and depths, making it well-suited for resource-limited BMS hardware.
* **Tracking Capacity Regeneration & Sudden Drops:** The fusion of local convolutional sensitivity and global attention enables stable tracking of nonlinear capacity regeneration spikes and abrupt degradation drops on unseen test cells.
* **Hyperparameter Robustness:** Systematic grid evaluation across hundreds of hyperparameter combinations demonstrates consistent convergence and high fitting stability without fragile manual tuning.

**Cross-Disciplinary Applicability:**  
Beyond lithium-ion battery SOH estimation, this **Linear Local-Global Attention + Multi-Scale Depthwise Separable Convolution** architecture is broadly applicable to **edge time-series forecasting, embedded Prognostics and Health Management (PHM), and lightweight industrial IoT monitoring**.

---

## 🔗 Related Work in Our Group (PHM & Intelligent Diagnostics)

* **SDTL (Journal of Power Sources, 2025):** *Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols* — [Project Page & Free PDF](https://zhao62.github.io/SDTL-Battery-SOH/)
* **TSRF (Measurement, 2025):** *Thermodynamic Simulation-assisted Random Forest: Towards explainable fault diagnosis of combustion chamber components of marine diesel engines* — [Project Page & Free PDF](https://zhao62.github.io/Thermodynamic-Simulation-Assisted-Random-Forest/)
* **CAAN (Ships and Offshore Structures, 2026):** *Control-aware affine network: a novel framework for reliable fault diagnosis of marine diesel engines in dynamic maneuvers* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Affine-Network/)
* **CA-DANN (Transactions of the Institute of Measurement and Control, 2026):** *Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/)

---

## 📝 Citation

If you find this framework or paper helpful for your research, please consider citing:

```bibtex
@article{li2024bmsformer,
  title={BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator},
  author={Li, Xiaopeng and Zhao, Minghang and Zhong, Shisheng and Li, Junfu and Fu, Song and Yan, Zhiqi},
  journal={Energy},
  volume={313},
  pages={134030},
  year={2024},
  publisher={Elsevier},
  doi={10.1016/j.energy.2024.134030}
}
```

---

## 📬 Contact

For academic inquiries or collaboration requests, please contact the corresponding author:  
**Minghang Zhao** (`zhaomh@hit.edu.cn`), Harbin Institute of Technology.

---

**Topics:** `Battery SOH Estimation` · `Lithium-Ion Battery` · `BMS` · `Lightweight Transformer` · `Linear Attention` · `Depthwise Separable Convolution` · `Time Series` · `PHM`
