# Adaptive Sparse LCU Compression for Quantum Differential Equation Solvers

**Harmonic Oscillator via LCU (Tao Framework) with Adaptive Sparse Optimization**

## GitHub Repository
[QVolution2026 Team QuantumKarma](https://github.com/LaxmiVarshithaCH/QVolution2026_Team_QuantumKarma)

## Overview

This project implements a quantum algorithm for solving linear differential equations using the Linear Combination of Unitaries (LCU) framework. We introduce **Adaptive Sparse LCU Compression**, a novel hardware-aware pruning strategy that:

- Removes negligible Taylor terms
- Reduces circuit depth by ~22%
- Reduces gate count by ~21%
- **Preserves energy conservation** and physical invariants
- Enables practical NISQ implementation

### Key Innovation

Unlike existing LCU implementations, our adaptive pruning strategy selectively removes higher-order terms while maintaining physical validity—proven through energy conservation analysis.



## Technical Highlights

### Algorithm Architecture
- **Quantum Framework:** Linear Combination of Unitaries (LCU) for Hamiltonian simulation
- **Innovation:** Adaptive sparse pruning of negligible Taylor coefficients
- **Result:** 20–22% reduction in circuit depth and gates while preserving energy conservation

### Physical Validation
- Energy conservation verified across all implementations
- Stability analysis shows robust numerical properties
- Harmonic oscillator dynamics validated through kinetic/potential energy analysis

### Hardware Efficiency
- Multi-controlled gate reduction improves NISQ feasibility
- Circuit depth: 103 → 80 (example: k=6)
- Gate count: 140 → 110 (example: k=6)

## Files in This Project

| File | Description |
|------|-------------|
| **QVolution_QuantumKarma.ipynb** | Main implementation with visualizations |
| **qvolution_quantumkarma.py** | Python version of notebook |
| **Documentation.pdf** | Complete technical details & figures |
| **Documentation.docx** | Original Word document |
| **assets/** | All diagrams and plots |

---

## For Full Technical Details

📄 **See [Documentation.pdf](Documentation.pdf)** for:
- Complete mathematical framework
- Detailed fidelity and resource analysis  
- Physical validation & energy conservation proofs
- Hardware efficiency comparisons
- Complexity analysis and scaling behavior
- All 14 figures and diagrams

*This README provides a high-level overview. The PDF contains the comprehensive technical exposition with full derivations, experimental results, and performance metrics.*

---

## Running the Code

### Technologies Used
- **Quantum Framework:** Classiq SDK v1.3.0
- **Classical Computation:** NumPy, SciPy
- **Visualization:** Matplotlib

### Quick Start
```bash
# Install dependencies
pip install classiq numpy scipy matplotlib

# Run the notebook
jupyter notebook QVolution_QuantumKarma.ipynb

# Or execute the Python version
python qvolution_quantumkarma.py
```

---

*Created as part of QVolution Hackathon 2026 - Team QuantumKarma*
