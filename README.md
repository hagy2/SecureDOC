# SecureDOC

**SecureDOC** is a modular, privacy-aware document processing pipeline designed for sensitive legal and administrative documents. It integrates translation, template-based document generation, classification, explainability (XAI), and security controls (integrity & encryption) into a single, auditable workflow.

This project was developed as part of an academic research thesis and is intended to demonstrate **responsible AI design** in high-risk document domains.

---

## 🔍 Core Objectives

* Secure handling of sensitive documents
* Controlled use of synthetic and template-filled data
* Explainable and auditable AI decisions
* Human-in-the-loop verification
* Compliance-oriented system design

---

## 🧱 System Architecture

```
Input Documents
   │
   ├── Translation Module (EN ↔ AR)
   │
   ├── Template Filling (Synthetic Generation)
   │
   ├── Classification Engine
   │       └── Secret / Non-Secret / Legal Classes
   │
   ├── Explainability (XAI)
   │       └── Token-level & feature-based explanations
   │
   ├── Integrity & Encryption Layer
   │       └── Sensitive-class protection
   │
   └── Audit Logs & Evaluation Outputs
```



---

## 🔁 Modules Overview

### 1️⃣ Translation Pipeline

* English ↔ Arabic document translation
* Based on MarianMT (Helsinki-NLP)
* Used as a preprocessing or augmentation step
* Explicitly **disabled for top-secret classes** unless authorized

Notebook: `translation_pipeline.ipynb`

---

### 2️⃣ Template Filling

* Deterministic document generation
* Uses predefined templates + external field sets
* Prevents uncontrolled text generation
* Supports masked or encrypted placeholders



---

### 3️⃣ Classification Engine

* Multi-class document classification
* Includes sensitive and secret document categories
* Integrated confidence thresholds
* Designed for human review escalation

Notebook: `02_classification.ipynb`

---

### 4️⃣ Explainable AI (XAI)

* Explains classification decisions
* Supports feature-based and token-level reasoning
* Designed to reduce black-box behaviour



---

### 5️⃣ Integrity & Encryption Layer

* Encryption applied to sensitive classes only
* Hash-based integrity verification
* Secure storage of protected outputs


---

### 6️⃣ Fake / Synthetic Data Evaluation

* Detects template leakage and memorisation
* Uses cosine similarity, BLEU, ROUGE
* Ensures synthetic data does not replicate templates

Notebook: `fake_data_evaluation.ipynb`

---

## 🔐 Security Principles

* **Least privilege**: sensitive classes processed conditionally
* **No raw secret data used for training**
* **Encrypted storage** for classified outputs
* **Audit logs** for all protected operations

---

## 🧪 Evaluation Strategy

* Classification accuracy and confidence analysis
* Template similarity checks for synthetic data
* Explainability sanity checks
* Manual validation for sensitive documents



---

## 🎓 Academic Context

This system was developed as part of a **Bachelor’s thesis** focusing on:



---

## ⚠️ Disclaimer

This project is for **research and educational purposes only**.


---


