# Nguyen Duy Khang

**AI Engineer** building applied machine learning systems, real-time computer vision pipelines, and enterprise AI agents. Currently an AI Engineering Intern at FPT Software HCM and pursuing a B.S. in Artificial Intelligence at FPT University (GPA 3.6/4.0).

## Selected Projects

### [ai-skill-validator](https://github.com/khangnd-design/ai-skill-validator) · `Python · GitHub Action · Copilot Studio`
Two-layer DLP validator and syntax-safe remediator for AI Skill packages (`.md`, `.py`, `.json`, `.html`) that catches hardcoded project codes, credentials, PII, internal infrastructure IDs, and business unit codes before publication. Enforces rules `L01–L06` with AST/JSON-verified rollback, SARIF 2.1.0 output, 21 benchmark fixtures, and 12 sanitized Power Automate cloud flows.

### [smart-traffic-vision](https://github.com/khangnd-design/smart-traffic-vision) · `Python · YOLO11s · ONNX · ByteTrack · FastAPI`
Five-class real-time traffic analytics pipeline (bus, construction, cyclist, pedestrian, vehicle) integrating ByteTrack multi-object tracking, bidirectional virtual line-crossing counting, and a FastAPI operations console. Benchmarked 4 detector backends on 970 test images: YOLO11s reached **0.7685 mAP@50** (0.7206 F1) at **33.08 FPS** on GPU (PyTorch) and **20.42 FPS** on CPU (ONNX).

### [hm-supply-chain-ai](https://github.com/khangnd-design/hm-supply-chain-ai) · `TypeScript · React · FastAPI · scikit-learn · Gemini API`
Full-stack demand forecasting and inventory simulation application serving dual `scikit-learn` models (monthly demand and safety-stock optimization) across 100 SKUs with runtime guardrail overrides. Includes a hybrid `google-genai` assistant with deterministic local ML/dataset fallback and automated `pytest` API integration tests.

### Vietnamese Social Media Emotion Recognition (1st Author) · `PyTorch · ViSoBERT · PhoBERT · XGBoost · WandB`
Evaluated 4 models across 4 scenarios on the UIT-VSMEC dataset (6,927 samples); refined 677 ambiguous `"Other"` labels via 3/4 human consensus, applied class-weighted loss, and tracked runs in WandB. Lifted XGBoost Weighted F1 from **46.67% to 72.27%** and reached **71.28% Accuracy** (**70.65% Weighted F1**) with ViSoBERT.

## Experience

**AI Engineering Intern, FPT Software HCM** (*Aug 2026 - Present*)
- Built the Copilot Studio compliance agent behind `ai-skill-validator` to enforce 5-layer security rules across 20 validation test cases with automated Excel reporting.
- Engineered a multi-topic YAML email workflow (`ProcessFolder`, `ParseDraft`, `CreateEmail`) to parse `.docx`/`.json` notification drafts and automate Outlook draft generation.
- Delivered 3 enterprise automation agents (Project Productivity WIP tracking, Monthly CSS Awards, and Birthday Happiness) along with SRS, Technical Design, and User Guides.

## Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **AI Agents & Automation** | Microsoft Copilot Studio, Power Platform, YAML Topics, Claude (Anthropic), Gemini API |
| **ML, NLP & Computer Vision** | PyTorch, YOLO11s, ONNX, ByteTrack, scikit-learn, XGBoost, BiLSTM, PhoBERT, ViSoBERT, WandB |
| **Backend & Web** | FastAPI, React, TypeScript, SQL |
| **Languages & Tooling** | Python, Git/GitHub, GitHub Actions, Jupyter Notebook, Microsoft Excel Automation |

## Certifications

- **Claude Certified Associate - Foundations**, Anthropic (*Nov 2026*)
- **Natural Language Processing Specialization**, DeepLearning.AI (*Nov 2026*)
- **Generative AI Software Engineering Specialization**, Vanderbilt University (*Jul 2026*)
- **IBM AI Developer Professional Certificate & IBM Introduction to Machine Learning**, IBM (*Feb 2026*)

## Contact

Binh Duong, Vietnam · [khangnd1007@gmail.com](mailto:khangnd1007@gmail.com)
