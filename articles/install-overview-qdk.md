---
title: Microsoft Quantum Development Kit installation and updates
description: Install or update the Microsoft Quantum Development Kit. Set up the VS Code extension or install the QDK Python package in a virtual environment.
author: azure-quantum-content
ms.author: quantumdocwriters
ms.date: 12/04/2026
ms.topic: how-to
ms.service: azure-quantum
ms.subservice: qdk
no-loc: ["Microsoft Quantum Development Kit", "QDK", "Visual Studio Code", "VS Code", "Q#", "OpenQASM", "Python", "Python Environments", "Jupyter", "Qiskit", "Azure Quantum", "PowerShell", "Bash", "Zsh"]
ai-usage: ai-assisted
uid: microsoft.quantum.install-qdk.overview
# Customer intent: As a quantum developer, I want to install or update the QDK so that I can develop and run quantum programs.
---

# How to install and update the QDK

The Microsoft Quantum Development Kit (QDK) extension adds Q# and OpenQASM support to Visual Studio Code (VS Code). The QDK Python package works in Python scripts and Jupyter notebooks. Use either tool on its own or both in the same project.

## Prerequisites

Your requirements depend on how you use the QDK.

- For the QDK extension, install the latest version of [VS Code](https://code.visualstudio.com/download).
- For the Python package, install `pip` and [Python](https://www.python.org/downloads/) 3.10 or later.
- If you work with Python in VS Code, install the [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) and the [Python Environments extension](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-python-envs). If you use notebooks in VS Code, also install the [Jupyter extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter).

You don't need an Azure account to use the QDK locally. To submit jobs to Azure Quantum, you need an Azure account and an Azure Quantum workspace. For setup instructions, see [Create an Azure Quantum workspace](xref:microsoft.quantum.how-to.workspace).

## Install and update the QDK extension for VS Code

The extension includes tools to write, debug, and run quantum programs in VS Code.

### Install the QDK extension

Install the [QDK extension](https://marketplace.visualstudio.com/items?itemName=quantum.qsharp-lang-vscode) from the Visual Studio Marketplace. To use the QDK without installing anything, open [VS Code for the Web](https://vscode.dev/quantum). For differences between the web and desktop versions, see [Different ways to run Q# programs](xref:microsoft.quantum.qsharp-ways-to-work).

### Update the VS Code extension

VS Code automatically updates enabled extensions by default. If VS Code prompts you after an update, select **Restart Extensions** to use the new version. If auto-update is off, see [Update an extension manually](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace#_update-an-extension-manually).

## Install and update the QDK Python package

Install and update the package in the Python environment that runs your scripts or notebooks.

### Create a Python virtual environment

A *virtual environment* is optional. It keeps the QDK and its dependencies separate from packages in other Python environments.

#### Use VS Code

In desktop VS Code, open the folder for your Python scripts or notebooks. If you already have a Python environment, open the Command Palette and run **Python: Select Interpreter**. Then choose the environment that you want to use. To create a new environment, follow these steps:

1. In the Command Palette, run **Python: Create Environment**.
1. Choose **Venv** and a Python version. Follow the prompts to create the environment.
1. Run **Python: Select Interpreter** and choose the new environment.

Open a new VS Code terminal after you select the interpreter. If VS Code doesn't activate your environment, use the activation command for your shell in [Use a terminal](#use-a-terminal).

#### Use a terminal

Open a terminal in the folder for your Python scripts or notebooks. If you already have an environment, run only the activation command for your shell and replace `.venv` with the path to your environment.

On Windows, run these commands in PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux, run these commands in Bash or Zsh.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install or update `qdk` in the same terminal so that `pip` uses the virtual environment you just activated.

### Install the QDK Python package

The base package has what you need to compile and simulate Q# and OpenQASM programs locally. To install it, run this command:

```console
python -m pip install qdk
```

An *extra* installs dependencies for an optional feature. For example, `qdk[azure]` installs the Azure Quantum Python SDK for job submission and `qdk[qiskit]` adds support for local Qiskit work. To submit Qiskit circuits to Azure Quantum, install both extras in one command:

```console
python -m pip install "qdk[azure,qiskit]"
```

To check which extras a module needs, see [Reference: QDK Python modules and extras](xref:microsoft.quantum.reference.qdk-python-package).

> [!NOTE]
> If you use Jupyter notebooks in VS Code, run `python -m pip install ipykernel` in your Python environment. In your notebook, use **Select Kernel** to choose that environment. Install `qdk[jupyter]` if you want interactive QDK visualizations.

### Update the QDK Python package

In your Python environment, add `--upgrade` to the command that you used to install the QDK. For the base package, run this command:

```console
python -m pip install --upgrade qdk
```

If your project uses extras, keep them in the command. For example, if you submit Qiskit circuits to Azure Quantum, run `python -m pip install --upgrade "qdk[azure,qiskit]"`.

> [!NOTE]
> If a Qiskit dependency conflicts with other packages, [create a new virtual environment](#create-a-python-virtual-environment) with a different name. In the new environment, install the QDK with the extras that your project needs.

To check the installed QDK version, run `python -m pip show qdk` in the same environment.

## Related content

- [Quickstart: Create your first Q# program](xref:microsoft.quantum.qsharp-quickstart)
- [How to submit jobs to Azure Quantum](xref:microsoft.quantum.submit-jobs)
- [How to install QDK for error correction](xref:microsoft.quantum.how-to.install-qdk-error-correction)
