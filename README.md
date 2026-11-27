# Quantum Kernel SVM Benchmark

> **!! Work in progress:** experiments are being added one at a time.

This project compares support vector machines that use a quantum kernel with classical SVMs on the same data. The goal is to find out, honestly and under fair conditions, when a quantum kernel helps, when it doesn't, and what limits it.

## Motivation

Machine learning is one of the most discussed applications of quantum computing, but it is still an open question whether quantum models offer any real advantage on practical data. Kernel methods are a clean place to test this, because a quantum kernel can be dropped into a standard SVM in place of a classical one, so the only thing that changes between the models is how similarity between data points is measured.

## Background

Quantum kernels were introduced by Havlíček et al. (2019), who showed that a quantum feature map can be used inside a standard SVM. Since then, later research has identified an important limitation: as the number of qubits grows, quantum kernel values can concentrate exponentially, so that all data points start to look equally similar and the model can no longer tell them apart. Noise is one of the causes of this effect, and it becomes stronger as circuits get deeper (Thanasilp et al., 2024). Research has also shown that the decline can be reduced by tuning the kernel bandwidth, a hyperparameter that scales the input data before it is encoded, and that with a well chosen bandwidth, performance can even improve as qubits are added (Shaydulin & Wild, 2022). This project tests these effects on a real medical dataset.

## Approach

A quantum kernel encodes each data point into a quantum state using a circuit whose gate angles are set by the data, called a feature map. The similarity between two points is then defined as the overlap between their quantum states, and the resulting kernel matrix is passed to a standard SVM.

The plan is to compare a quantum kernel SVM against linear, polynomial, and RBF SVMs, with every model tuned fairly using cross validation. The comparison will use two datasets. The first is the Breast Cancer Wisconsin dataset, reduced with PCA so that it fits on a small number of qubits. The second is Qiskit's ad hoc dataset (Havlíček et al., 2019), which is constructed so that a quantum kernel should be able to separate it. It serves as a control to check that the quantum pipeline works as expected before drawing conclusions from real data.

## Planned Experiments

1. **Accuracy:** classification accuracy of the quantum kernel compared with tuned classical kernels on both datasets.
2. **Scaling:** how performance changes as the number of qubits and features grows from 2 to 8.
3. **Kernel concentration and bandwidth:** whether kernel values concentrate as the number of qubits increases, which makes data points harder to tell apart, and whether tuning the kernel bandwidth reduces this effect.
4. **Noise:** how hardware noise affects the quantum kernel, using FakeTorino, a simulated noise model of of the real 133-qubit IBM Torino quantum processor.

## Status

The project is currently in its first stage, building the feature map, the quantum kernel, and the data pipeline. This README will be updated with results as each experiment is completed.

## References

- Havlíček, V., Córcoles, A. D., Temme, K., Harrow, A. W., Kandala, A., Chow, J. M., & Gambetta, J. M. (2019). Supervised learning with quantum-enhanced feature spaces. *Nature*, 567, 209–212. https://doi.org/10.1038/s41586-019-0980-2 ([arXiv](https://arxiv.org/abs/1804.11326))
- Shaydulin, R., & Wild, S. M. (2022). Importance of kernel bandwidth in quantum machine learning. *Physical Review A*, 106, 042407. https://doi.org/10.1103/PhysRevA.106.042407 ([arXiv](https://arxiv.org/abs/2111.05451))
- Thanasilp, S., Wang, S., Cerezo, M., & Holmes, Z. (2024). Exponential concentration in quantum kernel methods. *Nature Communications*, 15, 5200. https://doi.org/10.1038/s41467-024-49287-w ([arXiv](https://arxiv.org/abs/2208.11060))

---

Made with [Qiskit](https://www.ibm.com/quantum/qiskit) and [scikit-learn](https://scikit-learn.org/).
