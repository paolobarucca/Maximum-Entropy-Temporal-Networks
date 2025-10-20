# Maximum Entropy Temporal Networks — Code Repository  
Implementation of the framework introduced in _“Maximum Entropy Temporal Networks”_  
(P. Barucca, arXiv:2509.02098)

---

## 🧩 Overview  

Temporal networks — i.e., systems of time-stamped, directed interactions evolving continuously — pose modelling challenges that static network theory cannot capture.  
The paper **“Maximum Entropy Temporal Networks”** introduces a principled **maximum-entropy (MaxEnt)** framework for continuous-time temporal networks.  

By maximizing the **path entropy** of a marked point process under structural and temporal constraints, the model yields a **factorised form**:

\[
\lambda_{ij}(t) = \phi_r(t)\; w_{ij},
\]

where \(r\) indexes a partition of edges by type, \(\phi_r(t)\) is a time-dependent rate process for that partition, and \(w_{ij}\) are static mark weights representing the network structure.  

This decomposition allows independent control of **temporal dynamics** and **structural correlations**, leading to:  
- closed-form likelihoods and expectations for event counts, node strengths, and motif statistics;  
- analytical control of nonstationary dynamics, reciprocity, and burstiness;  
- tractable inference of both static and temporal components from data.  

👉 For full theoretical details, see the paper:  
[**Maximum Entropy Temporal Networks (Barucca, 2025)**](https://arxiv.org/pdf/2509.02098)

---

## 📁 Repository Structure  

| File | Description |
|------|--------------|
| **`LambdaSimulation.ipynb`** | Implements stochastic simulations of temporal networks under the MaxEnt framework. Generates event streams by sampling both the time process and mark weights. |
| **`LambdaFitting.ipynb`** | Contains routines for parameter inference — estimating structural weights \(w_{ij}\) and temporal intensity processes \(\phi_r(t)\) from observed data via maximum likelihood. |
| **`LambdaAnalytics.ipynb`** | Provides analytical and numerical tools to compute expected observables (e.g., unique edges, motif counts, burstiness, node strengths) and compare model predictions to data. |
| **`FrozenPaths.ipynb`** | A complete workflow combining simulation → fitting → analysis. Demonstrates the “frozen-path” surrogate experiments described in the paper, where a fitted intensity path is held fixed to test temporal feedback. |

---

## 🚀 Getting Started  

### Requirements  

- **Python 3.8+** (tested with 3.9 / 3.10)  
- **Jupyter Notebook or JupyterLab**  
- Core dependencies:
  ```bash
  pip install numpy scipy pandas matplotlib seaborn tqdm sympy
