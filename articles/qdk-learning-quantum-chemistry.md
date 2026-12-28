---
author: azure-quantum-content
description: Learn how to set up and use the Ground-State Molecular Energies with QPE notebook course in QDK Learning.
ms.date: 12/22/2026
ms.author: quantumdocwriters
ms.service: azure-quantum
ms.subservice: qdk
ms.topic: how-to
no-loc: ["Microsoft", "Microsoft Quantum", "Azure", "Azure Quantum", "Microsoft Quantum Development Kit", "Quantum Development Kit", "QDK", "QDK/Chemistry", "QDK Learning", "Visual Studio Code", "VS Code", "GitHub", "GitHub Copilot", "Copilot", "Copilot Chat", "Python", "Python Environments", "Jupyter", "Q#", "Hartree-Fock", "QPE", "qdk-chemistry", "Ground-State Molecular Energies with QPE"]
ai-usage: ai-assisted
title: Learn quantum chemistry with QDK Learning
uid: microsoft.quantum.how-to.qdk-learning-ground-state-energy
# Customer intent: As a quantum chemistry and quantum computing learner, I want to know how to use the QDK/Chemistry ground state energy course in QDK Learning.
---

# Learn quantum chemistry with QDK Learning

The **Ground-State Molecular Energies with QPE** course in QDK Learning shows how classical computational chemistry and quantum algorithms work together to estimate the ground-state electronic energy of a molecule. The Microsoft Quantum Development Kit (QDK) extension for Visual Studio Code (VS Code) includes QDK Learning.

In this course, you use the QDK for chemistry (QDK/Chemistry) library and quantum phase estimation (QPE) to estimate the energy of a stretched nitrogen molecule. The course uses Python notebooks to build and run Q# circuits on a local QDK simulator.

The course is for people who have introductory knowledge of quantum computing and quantum chemistry.

## What you learn

The course has seven units that guide you through the workflow.

| Unit                                   | What you learn                                                                            |
|----------------------------------------|-------------------------------------------------------------------------------------------|
| **Tutorial Overview**                  | Review the course workflow, required environment, and quantum chemistry background.       |
| **Energy and Accuracy**                | Define the target energy and the accuracy comparisons used in the course.                 |
| **Describing the Molecule**            | Define the stretched nitrogen molecule and construct a Hartree-Fock starting point.       |
| **Choosing the Active Space**          | Select the electrons and molecular orbitals for the correlated model.                     |
| **Mapping the Problem to Qubits**      | Map the active-space Hamiltonian to qubits.                                               |
| **Preparing the Trial State**          | Prepare an approximation of the target ground state.                                      |
| **Iterative Quantum Phase Estimation** | Estimate the energy with iterative QPE and compare the result with a classical reference. |

The course uses a compact molecular model that also has a classical solution. This approach lets you compare each quantum step's output with the corresponding classical result.

## Prerequisites

To work through the quantum chemistry course, you need:

- The latest version of [VS Code](https://code.visualstudio.com/download).
- The [QDK extension](https://marketplace.visualstudio.com/items?itemName=quantum.qsharp-lang-vscode) for VS Code, version 1.35.0 or later.
- The [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) for VS Code.
- The [Python Environments extension](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-python-envs) for VS Code.
- The [Jupyter extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) for VS Code.
- Python 3.11, 3.12, 3.13, or 3.14.
- QDK/Chemistry version 2.2.0 or later.
- A folder where QDK Learning can store your notebooks and progress.

To use the AI-assisted learning features, sign in to GitHub Copilot in VS Code.

You don't need an Azure subscription or an Azure Quantum workspace. The course runs locally on the QDK quantum simulators.

## Create a Python environment

The QDK extension includes a command that creates a Python virtual environment for quantum notebooks. The command requires the Python Environments extension.

To create the environment, follow these steps:

1. In VS Code, open the folder where you want to complete the course.
1. Select **View** > **Command Palette**.
1. Enter and select **QDK: Create a Microsoft Quantum Python virtual environment**.
1. Keep the default package selections, select **qdk-chemistry**, and then select **OK**.

The command creates a virtual environment named `.venv` in the current workspace. If the workspace already has a virtual environment, the command offers to update it.

> [!NOTE]
> The course requires `qdk-chemistry>=2.2.0`. The command installs an appropriate version in the new virtual environment.

:::image type="content" source="media/qdk-chem-create-virtual-environment.png" alt-text="Screenshot of the QDK package list in Visual Studio Code with qdk-chemistry selected.":::

## Start the quantum chemistry course

Start the course in the same folder where you created your Python environment.

1. On the **Activity Bar**, select the **Microsoft Quantum** icon.
1. If the workspace isn't set up for QDK Learning, select **Start learning**.
1. In the **Learning** view, select **Switch Course** for **Ground-State Molecular Energies with QPE**, or ask the QDK Learning agent to open the course.

If the Python or Jupyter extension is missing when you switch to the course, QDK Learning prompts you to install it.

QDK Learning creates editable Jupyter notebooks for the course and opens the notebook for the first incomplete unit. For a new course, that unit is **Tutorial Overview**. QDK Learning tries to set the notebook kernel to your Python virtual environment for the course.

## Complete a notebook unit

Each unit uses a separate Jupyter notebook. To complete a unit, follow these steps:

1. Run the environment check near the beginning of the notebook. If the check reports missing packages, see [Troubleshoot the Python environment](#troubleshoot-the-python-environment).
1. Read the notebook and run the code cells in order.
1. Complete each exercise in the indicated code cell and run the cell to check your solution.
1. Answer each quiz in the notebook.
1. At the end of the notebook, select the link to the next unit or select another unit in the **Learning** view.

The exercise code includes automatic validation. If your solution is correct, the cell runs successfully, and QDK Learning marks the exercise as complete. If your solution is incorrect, the cell output explains that your solution doesn't work.

QDK Learning tracks the code cells that you successfully run, including cells that aren't exercises. A quiz counts as complete only when you answer it correctly. The course and unit progress indicators update as you work.

> [!NOTE]
> The final circuit simulation in the **Iterative Quantum Phase Estimation** unit takes longer than the other required examples.

## Check your understanding with quizzes

Most units include quizzes about the unit's concepts. In the notebook, each quiz has the label **Check your understanding**. In the **Learning** view, each quiz appears as an activity in its unit, such as **Quiz 1.1**.

To answer a quiz, follow these steps:

1. Select an answer. If the quiz says **Select all that apply**, select each answer that applies.
1. Select **Check answer**. The quiz shows whether your answer is correct and explains your choices.
1. If your answer isn't correct, select **Try again** to choose a different answer, or select **Why is that wrong?** to ask the QDK Learning agent about your choices.

QDK Learning saves your quiz answers and feedback, so they're still there when you reopen the notebook.

> [!NOTE]
> If you set up QDK Learning in a folder before QDK extension version 1.35, the course notebooks in that folder don't include quizzes, even after you reset a unit. To use the quizzes, start the course in a new folder.

## Get help from Copilot

The quantum chemistry notebooks include buttons that ask the QDK Learning agent about the current cell.

- For an exercise cell, select **Ask for a Hint** in the cell status bar.

  :::image type="content" source="media/qdk-learning-chemistry-hint.png" alt-text="Screenshot of an exercise cell in the quantum chemistry course in Visual Studio Code. A yellow box highlights the Ask for a Hint button in the cell status bar.":::

- To learn more about a notebook concept, select **Explain** in the cell toolbar.

  :::image type="content" source="media/qdk-learning-chemistry-explain.png" alt-text="Screenshot of a code cell in the quantum chemistry course in Visual Studio Code. The cell toolbar shows the Explain button and its tooltip.":::

- For a quiz that you answer incorrectly, select **Why is that wrong?** in the quiz.
- Enter your own question in Copilot Chat while the QDK Learning agent is active.

Try these example prompts.

> Why does the active-space selection affect the number of qubits?

> Give me a hint for this exercise without showing the complete solution.

> Explain how the trial state affects quantum phase estimation.

## Reset a notebook unit

QDK Learning gives you an editable working copy of each notebook. The original course notebook remains available so that you can reset your work.

To reset a unit, follow these steps:

1. In the **Learning** view, open the shortcut menu for the unit that you want to reset.
1. Select **Reset Unit**.
1. In the confirmation message, select **Reset**.

To reset the unit that's open, select **Reset Unit** on the notebook toolbar instead.

When you reset a unit, QDK Learning replaces your working notebook with a new copy, which deletes all your changes. It also clears the unit's completion status and your quiz answers.

## Troubleshoot the Python environment

Use the following table to fix problems with your Python environment.

| Problem                                             | Resolution                                                                                                                                                                                  |
|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The environment check can't import `qdk_chemistry`. | Run **QDK: Create a Microsoft Quantum Python virtual environment** again. Choose **Update existing environment**, and select **qdk-chemistry**.                                             |
| The notebook uses the wrong Python kernel.          | On the notebook toolbar, select the kernel name, and then choose the Python environment that you created or updated. QDK Learning remembers the environment that you choose for the course. |
| VS Code can't open or run the notebook.             | Install and enable the Python and Jupyter extensions.                                                                                                                                       |
| The installed QDK/Chemistry version is too old.     | Update the workspace environment and check that it has `qdk-chemistry` version 2.2.0 or later.                                                                                              |

For more information about QDK/Chemistry requirements, see [How to install QDK for chemistry](xref:microsoft.quantum.how-to.install-qdk-chemistry).

## Save and resume your progress

QDK Learning stores your editable notebooks in the `qdk-learning/courses` folder and saves your progress and quiz answers in the `qdk-learning.json` file in the workspace root. The progress file also saves the Python environment that you choose for each course.

To resume the course, follow these steps:

1. Open the same workspace folder.
1. On the **Activity Bar**, select the **Microsoft Quantum** icon.
1. In the **Learning** view, select the unit where you want to continue.

## Related content

- [QDK Learning overview](xref:microsoft.quantum.overview.qdk-learning)
- [Welcome to QDK for chemistry](xref:microsoft.quantum.overview.qdk-chemistry)
- [QDK/Chemistry documentation](https://microsoft.github.io/qdk-chemistry/)
