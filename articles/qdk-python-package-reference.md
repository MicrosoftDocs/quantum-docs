---
title: QDK Python package modules and optional extras
description: Learn what QDK Python modules do, which come with the base package, and which optional extras you need for your quantum development workflow.
author: azure-quantum-content
ms.author: quantumdocwriters
ms.date: 12/09/2026
ms.topic: overview
ms.service: azure-quantum
ms.subservice: qdk
no-loc: ["Microsoft Quantum Development Kit", "QDK", "Python", "Q#", "OpenQASM", "Stim", "Azure Quantum", "Cirq", "Qiskit", "Jupyter", "QDK/Chemistry"]
ai-usage: ai-assisted
uid: microsoft.quantum.reference.qdk-python-package
# Customer intent: As a quantum developer who uses Python, I want to identify the modules and extras for my workflow so that I can install the dependencies I need.
---

# Reference: QDK Python modules and extras

The Microsoft Quantum Development Kit (QDK) includes the `qdk` Python package. This reference describes QDK modules and the extras they need, including how to combine extras for Azure Quantum integrations. The lists apply to [QDK 1.34.0](https://github.com/microsoft/qdk/releases/tag/v1.34.0).

An *extra* installs optional dependencies for a feature. For example, `qdk[azure]` installs the Azure Quantum Python SDK that `qdk.azure` uses. You don't need to install modules separately.

## Modules in the base package

These modules come with the base `qdk` package. No extras are needed.

| Module           | Use it to                                                                   |
|------------------|-----------------------------------------------------------------------------|
| `qdk.code`       | Use Q# and OpenQASM callables from Python.                                  |
| `qdk.estimator`  | Work with inputs and results for the legacy resource estimator.             |
| `qdk.openqasm`   | Compile and simulate OpenQASM programs.                                     |
| `qdk.qsharp`     | Load, run, and compile Q# code.                                             |
| `qdk.simulation` | Simulate compiled quantum programs and model noise or neutral atom devices. |
| `qdk.stim`       | Compile and simulate Stim circuits (experimental).                          |
| `qdk.test_utils` | Test Q# operations from Python.                                             |

## Modules that need extras

Install `qdk` with the extras for the modules you use. If a module needs two extras, include both in the same package specifier.

| Module             | Use it to                                                                                    | Package to install  |
|--------------------|----------------------------------------------------------------------------------------------|---------------------|
| `qdk.azure`        | Connect to Azure Quantum workspaces, submit jobs, and retrieve results.                      | `qdk[azure]`        |
| `qdk.azure.cirq`   | Submit Cirq circuits to Azure Quantum.                                                       | `qdk[azure,cirq]`   |
| `qdk.azure.qiskit` | Submit Qiskit circuits to Azure Quantum.                                                     | `qdk[azure,qiskit]` |
| `qdk.cirq`         | Run Cirq circuits on the QDK neutral atom simulator.                                         | `qdk[cirq]`         |
| `qdk.ec`           | Develop and test quantum error correction codes and protocols. This module is experimental.  | `qdk[ec]`           |
| `qdk.qiskit`       | Simulate or compile Qiskit circuits with QDK backends.                                       | `qdk[qiskit]`       |
| `qdk.qre`          | Estimate the qubits and runtime that a fault-tolerant quantum program needs.                 | `qdk[qre]`          |
| `qdk.widgets`      | Display interactive QDK visualizations in Jupyter.                                           | `qdk[jupyter]`      |

The `all` extra, `qdk[all]`, includes the dependencies for the extras listed here. The `ec` and `all` extras need Python 3.11 or later because they include the error correction dependencies. For platform details, see [How to install QDK for error correction](xref:microsoft.quantum.how-to.install-qdk-error-correction).

QDK for chemistry is a separate package, `qdk-chemistry`, not an extra of `qdk`. For instructions, see [How to install QDK for chemistry](xref:microsoft.quantum.how-to.install-qdk-chemistry).

## Related content

- [How to install and update the QDK](xref:microsoft.quantum.install-qdk.overview)
- [QDK Python API reference](/python/qdk/qdk)
