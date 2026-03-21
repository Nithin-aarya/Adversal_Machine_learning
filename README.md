# Simulated Adversarial Attacks on Smart Grid Environments using Grid2Op

## Overview

This project explores the impact of adversarial attacks on smart grid environments using the Grid2Op framework.

The goal is to simulate how malicious interventions can disrupt power grid operations and analyze the system’s resilience under such conditions.

The implementation is carried out in a Jupyter Notebook, with supporting analysis and results presented in a PowerPoint file.

---

## Objectives

* Simulate adversarial scenarios in power grid environments
* Analyze grid stability under attack conditions
* Study the effect of malicious actions on system performance
* Understand vulnerabilities in smart grid control systems

---

## Methodology

### Framework Used

* Grid2Op: A reinforcement learning-based simulation platform for power grid operations

### Approach

* Initialize a simulated smart grid environment
* Introduce adversarial actions such as:

  * Line disconnections
  * Overloading transmission lines
  * Manipulating grid topology
* Observe system response under attack conditions
* Evaluate the impact on grid stability and operation

---

## Project Files

* `adversarial attacks.ipynb` → Main implementation and simulation
* `Adversal_machine.pptx` → Project presentation and results

---

## Requirements

Install required dependencies:

```bash
pip install grid2op numpy matplotlib pandas
```

---

## How to Run

1. Launch Jupyter Notebook:

```bash
jupyter notebook
```

2. Open the notebook:

* `adversarial attacks.ipynb`

3. Run all cells sequentially to:

* Initialize the environment
* Execute adversarial scenarios
* Visualize results

---

## Experiments

The notebook includes simulations of:

* Normal grid operation
* Grid behavior under adversarial attacks
* Comparative analysis of system performance

---

## Results

* Adversarial actions significantly impact grid stability
* Certain attacks can lead to cascading failures
* System response varies based on attack type and severity
---

## Key Concepts

* Smart Grid Simulation
* Adversarial Attacks
* Power System Stability
* Reinforcement Learning Environments

---

## Future Work

* Implement defense mechanisms against adversarial attacks
* Apply reinforcement learning for automated grid protection
* Extend simulations to larger and more complex grid systems
* Real-time attack detection models

---

## Applications

* Smart grid security analysis
* Power system resilience testing
* Cyber-physical system research
* Energy infrastructure protection

