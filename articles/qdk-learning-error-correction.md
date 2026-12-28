---
title: Learn quantum error correction with QDK Learning
description: Learn how to set up and use the Develop and Test a QEC Protocol with QDK notebook course in QDK Learning to build and test quantum error correction protocols.
author: azure-quantum-content
ms.author: quantumdocwriters
ms.date: 12/23/2026
ms.topic: how-to
ms.service: azure-quantum
ms.subservice: qdk
no-loc: ["Microsoft Quantum Development Kit", "Microsoft Quantum", "Quantum Development Kit", "QDK", "QDK Learning", "Develop and Test a QEC Protocol with QDK", "QEC", "Visual Studio Code", "VS Code", "Python", "Python Environments", "Jupyter", "GitHub Copilot", "Copilot", "Copilot Chat", "Q#", "OpenQASM", "Quantum Intermediate Representation", "QIR", "qodec", "deq", "C4", "YAML", "Azure", "Azure Quantum", "Windows", "Linux", "Arm64"]
ai-usage: ai-assisted
uid: microsoft.quantum.how-to.qdk-learning-qec-protocol
# Customer intent: As someone interested in QEC research, I want to set up and use the QEC course in QDK Learning so that I can learn to build and test QEC protocols with the QDK.
---

# Learn quantum error correction with QDK Learning

The **Develop and Test a QEC Protocol with QDK** course in QDK Learning shows how to build a quantum error correction (QEC) protocol, test it for faults, and run logical experiments with it under noise. The Microsoft Quantum Development Kit (QDK) extension for Visual Studio Code (VS Code) includes QDK Learning.

In this course, you use the QDK error correction tools to define stabilizer codes, build and audit qodec protocols, upgrade gadgets for fault tolerance, and decode noisy simulations. A *qodec* is a formal description of an executable QEC protocol. A *gadget* is a circuit that implements one of the protocol's instructions. The course uses the $[[4,2,2]]$ C4 code as a running example. This code stores two logical qubits in four physical qubits. You work in Python notebooks, and later units also use Q# and OpenQASM to write logical programs.

The course is for people who are interested in QEC research and want to build protocols, analyze how faults affect them, and test them under realistic hardware noise. The course assumes that you know Python and the basics of quantum circuits and stabilizer codes, such as Pauli operators, stabilizers, logical operators, and syndromes.

## What you learn

The course has 11 units. After the **Tutorial Overview**, you develop a QEC protocol, test it for faults, and then use it to run logical experiments under noise.

| Unit                                               | What you learn                                                                                                                                          |
|----------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Tutorial Overview**                              | Set up your Python environment, and see how the QDK error correction tools work together.                                                               |
| **Defining and Profiling a Stabilizer Code**       | Define a stabilizer code, and compute its distance under different error models.                                                                        |
| **Building a Baseline Qodec and Instruction Sets** | Build a baseline qodec from a stabilizer code, and define the actions of its instructions.                                                              |
| **Inspecting Gadgets, Checks, and Readouts**       | Inspect how gadgets connect circuits and measurements to logical blocks and syndromes, and write parity checks and readouts.                            |
| **Validating and Auditing a Protocol**             | Check that each gadget circuit matches its declared instruction, audit the protocol, and derive missing equations.                                      |
| **Analyzing Gadget Distance and Circuit Faults**   | Compare code distance with gadget distance, and trace how a single physical fault causes a logical error.                                               |
| **Upgrading Gadgets for Fault Tolerance**          | Upgrade the syndrome extraction and state preparation gadgets to distance two, and save the upgraded protocol.                                          |
| **Compiling Logical Experiments from Q#**          | Declare qodec instructions as Q# operations, compile logical experiments to Quantum Intermediate Representation (QIR), and run them through your qodec. |
| **Calling Qodec Instructions from OpenQASM**       | Call qodec instructions from OpenQASM 3 programs, and write a YAML qodec bundle for them.                                                               |
| **Simulating and Decoding Under Noise**            | Simulate and decode logical experiments under noise, and compare error detection in the C4 code with error correction in the Steane code.               |
| **Capstone: Custom Gadgets and Hardware Noise**    | Add a custom instruction to the C4 protocol, verify that its gadget reaches distance two, and test the updated protocol under realistic hardware noise. |

## Prerequisites

To work through the error correction course, you need:

- The latest version of [VS Code](https://code.visualstudio.com/download).
- The [QDK extension](https://marketplace.visualstudio.com/items?itemName=quantum.qsharp-lang-vscode) for VS Code, version 1.35.0 or later.
- The [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) for VS Code.
- The [Python Environments extension](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-python-envs) for VS Code.
- The [Jupyter extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) for VS Code.
- Python 3.11, 3.12, 3.13, or 3.14.
- A folder where QDK Learning can store your notebooks and progress.

To use the AI-assisted learning features, sign in to GitHub Copilot in VS Code.

You don't need an Azure subscription or an Azure Quantum workspace. The course runs locally on the QDK quantum simulators.

## Create a Python environment

The QDK extension includes a command that creates a Python virtual environment for quantum notebooks. The command requires the Python Environments extension.

To create the environment, follow these steps:

1. In VS Code, open the folder where you want to complete the course.
1. Select **View** > **Command Palette**.
1. Enter and select **QDK: Create a Microsoft Quantum Python virtual environment**.
1. Keep the default package selections, select **qdk[ec]**, and then select **OK**.

The command creates a virtual environment named `.venv` in the current workspace. If the workspace already has a virtual environment, the command offers to update it.

The command doesn't install all the packages that the course needs. You install the rest from the **Tutorial Overview** notebook after you start the course.

## Start the error correction course

Start the course in the same folder where you created your Python environment.

1. On the **Activity Bar**, select the **Microsoft Quantum** icon.
1. If the workspace isn't set up for QDK Learning, select **Start learning**.
1. In the **Learning** view, select **Switch Course** for **Develop and Test a QEC Protocol with QDK**, or ask the QDK Learning agent to open the course.

If the Python or Jupyter extension is missing when you switch to the course, QDK Learning prompts you to install it.

QDK Learning creates editable Jupyter notebooks for the course and opens the notebook for the first incomplete unit. For a new course, that unit is **Tutorial Overview**. QDK Learning tries to set the notebook kernel to your Python virtual environment for the course.

## Install the course packages

The **Before you begin** section of the **Tutorial Overview** notebook installs the course packages and checks your Python environment. To finish your environment setup, follow these steps:

1. On the notebook toolbar, check that the kernel is the Python environment that you created or updated. If it isn't, select the kernel name, and then choose that environment.
1. In the **Before you begin** code cell, uncomment the `%pip install -r ../requirements.txt` line, and then run the cell.
1. When the installation finishes, select **Restart** on the notebook toolbar to restart the kernel.
1. Run the cell again to check your environment.

When your environment is ready, the environment check says that you're ready to continue. If something is wrong, the check explains how to fix it. For more help, see [Troubleshoot the Python environment](#troubleshoot-the-python-environment).

> [!NOTE]
> On Windows and Linux computers with Arm64 processors, the course doesn't install the deq decoder. The **Simulating and Decoding Under Noise** and **Capstone: Custom Gadgets and Hardware Noise** units use the built-in syndrome decoder instead. This decoder doesn't compute readout confidence scores.

## Complete a notebook unit

Each unit uses a separate Jupyter notebook. To complete a unit, follow these steps:

1. Read the notebook and run the code cells in order.
1. Complete each exercise in the indicated code cell and run the cell to check your solution.
1. At the end of the notebook, select the link to the next unit or select another unit in the **Learning** view.

Each unit after the **Tutorial Overview** has one exercise with automatic validation. If your solution is correct, the cell runs successfully, and QDK Learning marks the exercise as complete. If your solution is incorrect, the cell output explains that your solution doesn't work.

Each unit also has two knowledge check questions. Select a question to show its answer.

QDK Learning tracks the code cells that you successfully run, including cells that aren't exercises. The course and unit progress indicators update as you work.

## Get help from Copilot

The error correction notebooks include buttons that ask the QDK Learning agent about the current cell.

- For an exercise cell, select **Ask for a Hint** in the cell status bar.
- To learn more about a notebook concept, select **Explain** in the cell toolbar.
- Enter your own question in Copilot Chat while the QDK Learning agent is active.

Try these example prompts.

> Why does a protocol that passes its audit still need gadget distance analysis?

> Give me a hint for this exercise without showing the complete solution.

> Explain how a flag ancilla catches faults during state preparation.

## Reset a notebook unit

QDK Learning gives you an editable working copy of each notebook. The original course notebook remains available so that you can reset your work.

To reset a unit, follow these steps:

1. In the **Learning** view, open the shortcut menu for the unit that you want to reset.
1. Select **Reset Unit**.
1. In the confirmation message, select **Reset**.

To reset the unit that's open, select **Reset Unit** on the notebook toolbar instead.

When you reset a unit, QDK Learning replaces your working notebook with a new copy, which deletes all your changes. It also clears the unit's completion status.

## Troubleshoot the Python environment

Use the following table to fix problems with your Python environment.

| Problem                                                        | Resolution                                                                                                                                                                                  |
|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The environment check reports missing packages.                | Check that the notebook uses the Python environment that you created or updated. Then run `%pip install -r ../requirements.txt` in the **Before you begin** cell, and restart the kernel.   |
| The environment check reports that the QDK version is too old. | Run `%pip install -r ../requirements.txt` in the **Before you begin** cell, and restart the kernel. The course requires `qdk` version 1.34.0 or later.                                      |
| The notebook uses the wrong Python kernel.                     | On the notebook toolbar, select the kernel name, and then choose the Python environment that you created or updated. QDK Learning remembers the environment that you choose for the course. |
| The package installation fails.                                | Check that your environment uses Python 3.11, 3.12, 3.13, or 3.14.                                                                                                                          |
| VS Code can't open or run the notebook.                        | Install and enable the Python and Jupyter extensions.                                                                                                                                       |

For more information about the QDK error correction packages, see [How to install QDK for error correction](xref:microsoft.quantum.how-to.install-qdk-error-correction).

## Save and resume your progress

QDK Learning stores your editable notebooks in the `qdk-learning/courses` folder and saves your progress in the `qdk-learning.json` file in the workspace root. The progress file also saves the Python environment that you choose for each course.

To resume the course, follow these steps:

1. Open the same workspace folder.
1. On the **Activity Bar**, select the **Microsoft Quantum** icon.
1. In the **Learning** view, select the unit where you want to continue.

## Related content

- [QDK Learning overview](xref:microsoft.quantum.overview.qdk-learning)
- [Get started with QDK for error correction](xref:microsoft.quantum.overview.qdk-for-error-correction)
- [How to install QDK for error correction](xref:microsoft.quantum.how-to.install-qdk-error-correction)
- [Introduction to quantum error correction](xref:microsoft.quantum.concepts.qec)
