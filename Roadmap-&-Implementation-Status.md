**Status:** Active Development  
**Current Focus:** Transitioning from Graph Infrastructure (Phase 2) to ML Intelligence Pipeline (Phase 3)  
**Audience:** Contributors, Maintainers, Technical Stakeholders  

## 1. Executive Status Summary

Netra v2 is currently in a **mid-transition phase**. The distributed infrastructure and knowledge graph are operational and stable, allowing the system to function as a modern Attack Surface Management (ASM) platform.

The development focus is now shifting to the **Intelligence Layer**—replacing heuristic rules with trained ML models.

### High-Level Phase Status

| Phase | Component | Status | Notes |
| :--- | :--- | :---: | :--- |
| **Phase 1** | Core Infrastructure | 🟢 **COMPLETE** | Redis, workers, orchestration stable. |
| **Phase 2** | Knowledge Graph | 🟡 **LARGELY COMPLETE** | Neo4j live; some edge types pending. |
| **Phase 3** | ML Intelligence | 🟠 **PARTIAL** | Heuristic-based; ML pipeline in progress. |


## 2. Phase 2: Knowledge Graph & Discovery

** Goal:** Implement a scalable Asset Discovery & Relationship Engine.

### Status Breakdown

#### **A. Neo4j Integration** (✅ COMPLETE)
* `main.py` connects successfully.
* `sync_graph_results` maps scan results into graph nodes.

#### **B. Asset Graph Model** (🟡 PARTIAL)
* **Implemented Nodes:**
    * `Domain`
    * `IPAddress`
    * `Service` (Ports)
    * `Vulnerability`
* **Missing / Pending:**
    * `Cert` nodes
    * `ISSUED_TO` edges (from SSL/TLS scan data)

#### **C. Graph Edges** (🟡 PARTIAL)
* **Implemented:**
    * `RESOLVES_TO`
    * `EXPOSES`
    * `HAS_VULNERABILITY`
* **Pending:**
    * `HOSTED_ON` (Cloud asset mapping)

#### **D. Visualization** (✅ COMPLETE)
* Force-directed graph renders live data from `/api/graph`.

> **⚠️ Immediate Action Items**
> * Parse SSL/TLS scan output to generate `Cert` nodes.
> * Implement cloud asset mapping for `HOSTED_ON` edges.

## 3. Phase 3: ML Pipeline & Advanced Intelligence

** Goal:** Replace heuristics with trained ML models and enable advanced analysis.

### Status Breakdown

| Feature | Status | Details |
| :--- | :---: | :--- |
| **False Positive Reduction** | 🟠 HEURISTIC | Currently using rule-based scoring (Critical x10, High x5) stored in Neo4j. This serves as the Day-1 baseline. |
| **Binary Classifiers** | 🔴 PENDING | No trained `sklearn` / `PyTorch` models implemented yet. |
| **Zombie API NLP** | 🔴 PENDING | API fuzzing is enabled, but NLP-based response analysis is not yet integrated. |
| **Active Verification** | 🟡 PARTIAL | Deep reconnaissance exists; Automated Proof-of-Exploitation is limited to select Ruby modules. |

> **⚠️ Immediate Action Items**
> * Replace heuristic scoring with ML model (`RandomForest` or `XGBoost`).
> * Integrate NLP pipeline using **SpaCy** or **Transformers**.


## 4. Cold Start ML Strategy (Software 2.0)

*Because labeled security data is scarce, Netra uses weak supervision and synthetic data to bootstrap ML models.*

### **Strategy A: Weak Supervision **
* **Concept:** Existing heuristics act as Labeling Functions (LFs).
* **Execution:**
    1. Decompose `risk_score` into functions (e.g., `LF_HAS_CRITICAL`, `LF_HIGH_PORTS`).
    2. Use **Snorkel** to generate probabilistic labels.
    3. Train a classifier on this weakly labeled data.
* **Benefit:** Enables ML training without manual human labeling.

### **Strategy B: Synthetic Data Generation**
* **Concept:** Use LLMs to generate rare-event training data.
* **Execution:** Generate ~10k synthetic "Zombie API" responses and train **DistilBERT** or **XGBoost** on this synthetic corpus.
* **Constraint:** **LLMs are never used in live scanning** to maintain low latency and cost control.

### **Strategy C: Optimized Transfer Learning**
* **Concept:** Avoid deploying heavy transformers on every worker node.
* **Architecture:**
    * **Ingestion Worker:** Fast, I/O-bound tasks.
    * **ML Worker:** GPU-enabled, runs **CodeBERT** inference.
* **Result:** Inference results asynchronously update the Knowledge Graph.

## 5. Architectural Roadmap (Next Steps)

### **Phase 3.1: Data Lake (MinIO)**
* **Task:** Persist raw scan JSON outputs to MinIO (S3-compatible).
* **Reason:** Neo4j stores topology, but ML training requires the raw text, logs, and payload history.

### **Phase 3.2: Heuristic-First ML Pipeline**
The workflow for the immediate future:
1. **Scan:** Run existing discovery logic.
2. **Label:** Apply Snorkel labeling functions to data.
3. **Train:** Train `sklearn.RandomForest`.
4. **Infer:** Workers load `model.pkl` and predict risk score.

### 🤝 Contributor Notes

* **Phase 2 tasks** are ideal for **Graph & Backend** contributors (Python, Neo4j, Cypher).
* **Phase 3 tasks** are ideal for **ML & Data Engineering** contributors (Scikit-Learn, PyTorch, Snorkel).
* *Note: Most ML work can be performed offline using the MinIO datasets.*