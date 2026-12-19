<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Nguyen Duy Khang — AI Engineer specializing in Applied ML, Computer Vision, and Enterprise AI Agents" src="./assets/banner-light.svg" width="100%" />
</picture>

**AI Engineer** building applied machine learning systems, real-time computer vision pipelines, and enterprise AI agents. Currently an **AI Engineering Intern at FPT Software HCM** and pursuing a **B.S. in Artificial Intelligence at FPT University** (GPA 3.6/4.0).

<p>
  <a href="mailto:khangnd1007@gmail.com"><img src="https://img.shields.io/badge/Email-khangnd1007%40gmail.com-0f172a?style=flat-square&logo=gmail&logoColor=white" alt="Email khangnd1007@gmail.com" /></a>
  <a href="https://github.com/khangnd-design?tab=repositories"><img src="https://img.shields.io/badge/GitHub-khangnd--design-1f2937?style=flat-square&logo=github&logoColor=white" alt="GitHub repositories for khangnd-design" /></a>
  <img src="https://img.shields.io/badge/Role-AI%20Intern%20%40%20FPT%20Software-0369a1?style=flat-square" alt="AI Engineering Intern at FPT Software" />
  <img src="https://img.shields.io/badge/Location-Binh%20Duong%2C%20Vietnam-334155?style=flat-square" alt="Location: Binh Duong, Vietnam" />
</p>

---

## Selected Projects

### [ai-skill-validator](https://github.com/khangnd-design/ai-skill-validator) &nbsp;[![CI Status](https://github.com/khangnd-design/ai-skill-validator/actions/workflows/ci.yml/badge.svg)](https://github.com/khangnd-design/ai-skill-validator/actions/workflows/ci.yml)
`Python` · `GitHub Action` · `Copilot Studio` · `Power Automate` · `SARIF 2.1.0`

- **Mechanism:** Two-layer DLP validator and syntax-safe remediator for AI Skill packages (`.md`, `.py`, `.json`, `.html`) that detects hardcoded project codes, credentials, PII, internal infrastructure IDs, and business unit codes before publication.
- **Verification:** Enforces rules `L01–L06` with AST/JSON-verified rollback, SARIF 2.1.0 output, **21 benchmark fixtures**, and **12 sanitized Power Automate cloud flows**.

### [smart-traffic-vision](https://github.com/khangnd-design/smart-traffic-vision) &nbsp;[![CI Status](https://github.com/khangnd-design/smart-traffic-vision/actions/workflows/ci.yml/badge.svg)](https://github.com/khangnd-design/smart-traffic-vision/actions/workflows/ci.yml)
`Python` · `YOLO11s` · `ONNX` · `ByteTrack` · `FastAPI`

- **Mechanism:** Five-class real-time traffic analytics pipeline (`bus`, `construction`, `cyclist`, `pedestrian`, `vehicle`) integrating ByteTrack multi-object tracking, bidirectional virtual line-crossing counting, and a FastAPI operations console.
- **Verification:** Benchmarked 4 detector backends on **970 test images**; YOLO11s reached **0.7685 mAP@50** (0.7206 F1) at **33.08 FPS** on GPU (PyTorch) and **20.42 FPS** on CPU (ONNX).

### [hm-supply-chain-ai](https://github.com/khangnd-design/hm-supply-chain-ai) &nbsp;[![CI Status](https://github.com/khangnd-design/hm-supply-chain-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/khangnd-design/hm-supply-chain-ai/actions/workflows/ci.yml)
`TypeScript` · `React` · `FastAPI` · `scikit-learn` · `Gemini API`

- **Mechanism:** Full-stack demand forecasting and inventory simulation control tower serving dual `scikit-learn` models (monthly demand and safety-stock optimization) across **100 SKUs** with runtime guardrail overrides.
- **Verification:** Includes a hybrid `google-genai` assistant with deterministic local ML/dataset fallback and automated `pytest` API integration tests.

<details>
<summary><strong>Research (1st Author): Vietnamese Social Media Emotion Recognition</strong> · <code>PyTorch · ViSoBERT · PhoBERT · XGBoost · WandB</code></summary>

<br />

- **Scope:** Evaluated 4 models across 4 scenarios on the **UIT-VSMEC** dataset (6,927 samples); refined 677 ambiguous `"Other"` labels via 3/4 human consensus, applied class-weighted loss, and tracked experiments in WandB.
- **Results:** Lifted XGBoost Weighted F1 from **46.67% to 72.27%** and achieved **71.28% Accuracy** (**70.65% Weighted F1**) with ViSoBERT.

</details>

---

## Experience

**AI Engineering Intern, FPT Software HCM** *(Aug 2026 - Present)*

- **AI Governance & DLP:** Built the Copilot Studio compliance agent behind `ai-skill-validator` to enforce 5-layer security rules across 20 validation test cases with automated Excel reporting.
- **Document & Email Automation:** Engineered a multi-topic YAML email workflow (`ProcessFolder`, `ParseDraft`, `CreateEmail`) to parse `.docx`/`.json` notification drafts and automate Outlook draft generation.
- **Enterprise Agent Delivery:** Shipped 3 internal automation agents (Project Productivity WIP tracking, Monthly CSS Awards, and Birthday Happiness) with SRS, Technical Design, and User Guides.

---

## Technical Stack

| Domain | Core Technologies |
| :--- | :--- |
| **AI Agents & Automation** | Microsoft Copilot Studio, Power Platform, YAML Topics, Claude (Anthropic), Gemini API |
| **ML, NLP & Computer Vision** | PyTorch, YOLO11s, ONNX, ByteTrack, scikit-learn, XGBoost, BiLSTM, PhoBERT, ViSoBERT, WandB |
| **Backend & Web** | FastAPI, React, TypeScript, SQL |
| **Languages & Tooling** | Python, Git/GitHub, GitHub Actions, Jupyter Notebook, Microsoft Excel Automation |

---

## Certifications

| Certification | Issuer | Date |
| :--- | :--- | :--- |
| **Claude Certified Associate - Foundations** | Anthropic | Nov 2026 |
| **Natural Language Processing Specialization** | DeepLearning.AI | Nov 2026 |
| **Generative AI Software Engineering Specialization** | Vanderbilt University | Jul 2026 |
| **IBM AI Developer Professional Certificate & Intro to ML** | IBM | Feb 2026 |

---

Open to AI Engineering roles, applied ML collaborations, and technical discussions. Reach out at [khangnd1007@gmail.com](mailto:khangnd1007@gmail.com).
