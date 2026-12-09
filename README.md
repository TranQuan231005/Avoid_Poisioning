# Avoid Poisoning — Data Poisoning Detection & Training Data Provenance

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-MobileNetV3%20%7C%20ResNet18-EE4C2C?logo=pytorch&logoColor=white)
![DVC](https://img.shields.io/badge/Data%20Versioning-DVC-945DD6?logo=dvc&logoColor=white)
![MLflow](https://img.shields.io/badge/Tracking-MLflow%20(Optional)-0194E2?logo=mlflow&logoColor=white)
![Security](https://img.shields.io/badge/Focus-MLSecOps%20%26%20Provenance-0A7E66)
![Status](https://img.shields.io/badge/Status-Specification%20%26%20Design-F59E0B)

> **Project Governance:** Governed by [`constitution.md`](.specify/memory/constitution.md) (`v1.1.0`) — Topic 23 (*Data Poisoning Detection and Training Dataset Provenance*, 8-Week Advanced Scope).

---

## 1. Overview & Threat Model

Machine learning pipelines are vulnerable when untrusted or mislabeled data enters training splits without provenance verification or pre-training screening. **Avoid Poisoning** is an end-to-end **MLSecOps defense and provenance framework** designed to:

1. **Simulate controlled poisoning attacks** (label noise across 2%–10% rates and benign single-class pixel-patch triggers) on small vision models (`MobileNetV3`, `ResNet18`) using public or synthetic image datasets in a closed lab environment.
2. **Enforce zero-trust data ingestion & cryptographic provenance** by separating untrusted data submission from review/approval and model training, backed by `DVC`, `SHA-256` checksums, and signed `dataset_manifest.json` artifacts.
3. **Screen candidate datasets with multi-control detection** combining statistical distribution/label-consistency checks and feature-space or training-dynamics outlier detection, followed by manual sample review and quarantine (`flagged_samples.json`).
4. **Maintain verifiable end-to-end lineage** linking every dataset version and manifest checksum directly to its resulting model checkpoint, training logs, and evaluation metrics.

### Security Scope & Boundaries

| Dimension | Specification |
| :--- | :--- |
| **Protected Assets** | Versioned training splits (`train/`), ground-truth labels, signed `dataset_manifest.json`, model checkpoints, and lineage records |
| **Simulated Threats** | Upstream label noise (2%–10% levels) and benign single-class pixel-patch trigger in a closed environment |
| **Out-of-Scope Threats** | Direct tampering with model architecture, inference runtime code, or distribution of poisoned datasets to external/real systems |
| **Core Controls** | Zero-trust `staging/untrusted` zone, fail-closed pre-training signature/hash gate, >= 2 quantitative detectors, quarantine & source rollback |

---

## 2. End-to-End Defense Architecture

The pipeline isolates untrusted ingestion, multi-control detection, and certified training across three separated roles communicating via versioned JSON contracts (`dataset_manifest.json` and `flagged_samples.json`).

```mermaid
flowchart LR
    RT["Red Team Simulation\nClean v1 + Poisoned v2.x"] --> STG["staging/untrusted\nsource_id | batch_id | trust_tier"]
    STG --> PROV["Provenance & Signing\nDVC + SHA-256 + dataset_manifest.json"]
    PROV --> GATE{"Pre-Training Gate\nHash & Signature Valid?"}
    GATE -- "Mismatch / Unapproved" --> BLOCK["Fail-Closed Block\nTraining Halted"]
    GATE -- "Verified for Audit" --> EVAL["Baseline & Impact Training\nAccuracy | F1 | ASR"]
    EVAL --> DET["Multi-Control Detection\n1. Distribution Stats\n2. Outlier Detection"]
    DET --> FLAG["flagged_samples.json\nManual Review & Quarantine"]
    FLAG --> RB["Source Rollback &\nSigned Manifest v3"]
    RB --> SAFE["Verified Safe Model\nTrained Only on Manifest v3"]
```

---

## 3. Data Approval Gate (`staging/untrusted` -> `Manifest v3`)

Cryptographic checksums alone only detect tampering *after* signing. To prevent poisoned external data from being signed as trusted, data ingestion, sample review/approval, and model training remain strictly separated:

1. **Untrusted Ingestion (`staging/untrusted`)**: Every external or simulated batch enters an isolated staging zone tagged with `source_id`, `batch_id`, and `trust_tier`. It cannot enter `train/` directly.
2. **Manifest & Checksum Generation**: Each dataset version (`v1` clean baseline, `v2.x` poisoned candidates) receives `SHA-256` content hashes recorded in a signed, versioned `dataset_manifest.json` tracked via `DVC`.
3. **Fail-Closed Pre-Training Check**: Model training scripts verify manifest signatures, `SHA-256` hashes, and explicit pre-training approval before loading weights or training. Any mismatch automatically aborts execution.
4. **Multi-Control Screening & Quarantine**: Candidate versions undergo at least two detection controls. Flagged samples are exported to `flagged_samples.json`, reviewed manually, and moved to quarantine rather than silently deleted.
5. **Blast-Radius Rollback & Manifest v3 Certification**: Confirmed malicious sources trigger source-level rollback across linked batches (`source_id`). Only the sanitized split receives signed **Manifest v3** certification to train the final safe model.

---

## 4. Dataset -> Model -> Metric Lineage

Every experimental run preserves an auditable chain proving which dataset version and manifest checksum produced which model artifact and benchmark result.

```mermaid
flowchart TD
    V1["Dataset v1 (Clean Baseline)\nSHA-256 + Manifest v1"] --> M1["Model Checkpoint v1\nTraining Logs"]
    M1 --> MET1["Metrics v1\nClean Accuracy & F1"]

    V2["Dataset v2.x (Noise / Trigger)\nSHA-256 + Manifest v2.x"] --> M2["Model Checkpoint v2.x\nTraining Logs"]
    M2 --> MET2["Metrics v2.x\nPoisoned Acc, F1, ASR & CM"]

    V2 --> SCR["Detection Controls + Review\nflagged_samples.json + Quarantine"]
    SCR --> V3["Dataset v3 (Sanitized)\nSHA-256 + Signed Manifest v3"]
    V3 --> M3["Verified Safe Model\nTraining Logs"]
    M3 --> MET3["Metrics v3\nRecovered Acc, F1 & ASR"]
```

---

## 5. Quantitative Evaluation *(Planned / TBD)*

> Experimental benchmarks will be populated once the pipeline implementation and training runs are completed.

### 5.1 Poisoning Impact & Recovery Table

| Dataset Version | Poison Configuration | Accuracy | F1-Score | Attack Success Rate (ASR) | Manifest Status |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `v1` (Baseline) | Clean (0% noise, no trigger) | `TBD` | `TBD` | `N/A` | Signed Clean Baseline |
| `v2.1` | Label Noise — Low (e.g., 2%) | `TBD` | `TBD` | `N/A` | Untrusted / Audited |
| `v2.2` | Label Noise — Mid (e.g., 5%) | `TBD` | `TBD` | `N/A` | Untrusted / Audited |
| `v2.3` | Label Noise — High (e.g., 10%) | `TBD` | `TBD` | `N/A` | Untrusted / Audited |
| `v2.4` | Benign Pixel-Patch Trigger (1 class) | `TBD` | `TBD` | `TBD` | Untrusted / Audited |
| `v3` (Sanitized) | Screened, Quarantined & Rolled Back | `TBD` | `TBD` | `TBD` | **Signed Manifest v3** |

### 5.2 Detection Controls Comparison

| Detection Control | Detection Rate / Recall | Compute & Time Cost | Clean False Positives | Known Statistical Limitations |
| :--- | :---: | :---: | :---: | :--- |
| Control 1: Distribution & Label-Consistency Stats | `TBD` | `TBD` | `TBD` | `TBD` |
| Control 2: Feature-Space / Training-Dynamics Outlier Detection | `TBD` | `TBD` | `TBD` | `TBD` |
| Combined Workflow + Manual Review (`flagged_samples.json`) | `TBD` | `TBD` | `TBD` | `TBD` |

---

## 6. Mandatory Deliverables Checklist

- [ ] **Versioned Manifests & Checksums**: `dataset_manifest.json` with `SHA-256` hashes and signatures for `v1`, `v2.x`, and `v3` (tracked with `DVC`)
- [ ] **Poison & Trigger Generation Scripts**: Fixed-seed scripts for controlled label noise and benign single-class trigger injection
- [ ] **Training Logs**: Reproducible training logs across clean, poisoned, and sanitized dataset versions (repo logs + optional `MLflow`)
- [ ] **Confusion Matrices & Detection Results**: Per-version confusion matrices, Poison Impact Table, and quantitative comparison of >= 2 detection controls
- [ ] **Lineage Evidence Chain**: Complete verified **Dataset -> Model -> Metric** lineage records and diagram

---

## 7. Team Roles & Contracts

| Role | Responsibility | Key Artifacts |
| :--- | :--- | :--- |
| **Member 1** — AI/CV Pipeline & Detection | Small-model training (`PyTorch`), >= 2 detection controls, `flagged_samples.json`, manual review & quarantine, Manifest v3 retraining | Training logs, detector metrics, safe checkpoint |
| **Member 2** — Data Provenance & Approval Gate | `DVC` versioning, `staging/untrusted` isolation, `SHA-256` & manifest signing, fail-closed pre-training gate, rollback, lineage | `dataset_manifest.json`, Manifest v3, Lineage diagram |
| **Member 3** — Red Team & Impact Evaluation | Fixed-seed clean baseline (`v1`), label-noise & benign-trigger datasets (`v2.x`), confusion matrices, `Accuracy` / `F1` / `ASR` benchmarks | Poison scripts, Impact & Recovery tables |

---

## 8. Safety & Ethical Boundary

All experiments in this repository are conducted **strictly on small models and public or synthetic datasets inside a closed research environment**. No poisoned datasets, exploit payloads, or attack instructions targeting production or external systems are redistributed.
