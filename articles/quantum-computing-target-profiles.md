---
author: azure-quantum-content
description: This article provides an overview of the QIR target profiles in the QDK.
ms.date: 12/07/2026
ms.author: quantumdocwriters
ms.service: azure-quantum
ms.subservice: core
ms.topic: how-to
no-loc: ["QDK", "Microsoft", "Quantum Development Kit", "Azure Quantum", "QIR", "Base", "Adaptive RI", "Adaptive RIF", "Adaptive", "Unrestricted", "OpenQASM", "Qiskit", "Pasqal", "Pulser"]
title: Azure Quantum QIR target profiles in the QDK 
uid: microsoft.quantum.target-profiles
# Customer intent: As a quantum developer, I want to learn about QIR target profiles in the QDK and how to choose the correct target profile for my program and quantum hardware.
---

# QIR target profiles in the QDK

Quantum computing is still an emerging technology. Not all quantum hardware can run all quantum programs. For example, only certain hardware can do mid-circuit measurements, which are required to run programs with conditional branches based on qubit measurement results.

The Microsoft Quantum Development Kit (QDK) supports several QIR target profiles for different hardware capabilities. When you submit a program to run on Azure Quantum, the QDK converts your program to quantum intermediate representation (QIR) format. QIR doesn't depend on your programming language or on the type of quantum hardware that runs your program.

For more information about QIR, see [Quantum intermediate representation](xref:microsoft.quantum.concepts.qir).

## Choose a target profile

Azure Quantum and the QDK support several QIR target profiles. Your target profile determines which of these operations can depend on qubit measurement results while the quantum program runs:

- Conditional branches with `if` statements
- Integer calculations
- Floating-point calculations
- Fixed and unbounded loops

Compiling to QIR turns your code into instructions for a quantum target. Any profile supports calculations, branches, and loops if the compiler, not the target, can do the calculations and make the decisions. The target profile determines which calculations and decisions can happen on the target while the quantum program runs.

The following table compares the QDK target profiles, from most to least restrictive. The columns show support for branches, calculations, and loops that depend on qubit measurement results.

| Target profile | Conditional branches | Integer calculations | Floating-point calculations | Loops |
|----------------|----------------------|----------------------|-----------------------------|-------|
| Base           | No                   | No                   | No                          | No    |
| Adaptive RI    | Yes                  | Yes                  | No                          | No    |
| Adaptive RIF   | Yes                  | Yes                  | Yes                         | No    |
| Adaptive       | Yes                  | Yes                  | Yes                         | Yes   |
| Unrestricted   | Yes                  | Yes                  | Yes                         | Yes   |

Even with Base, the compiler can do integer and floating-point calculations, choose branches, and expand loops before the quantum program runs.

### Azure Quantum provider support

### Base QIR profile

The base QIR target profile is the most restrictive one. Use the base profile for simpler programs that don't use classical programming structures like branches and loops. If your quantum hardware target can't perform mid-circuit measurements, use the base profile.

The following Azure Quantum targets can run programs that use the base QIR profile.

| Provider | Simulator         | QPU             |
|----------|-------------------|-----------------|
| IonQ     | `ionq.simulator`  | `ionq.qpu.*`    |
| Rigetti  | `rigetti.sim.*`   | `rigetti.qpu.*` |
The following table lists the QIR target profiles supported by Azure Quantum providers. Quantinuum's Adaptive RI targets also support Base programs. See the provider articles for target IDs and availability.

| Provider                                                           | Supported QIR target profiles               |
|--------------------------------------------------------------------|---------------------------------------------|
| [IonQ provider](xref:microsoft.quantum.providers.ionq)             | Base                                        |
| [Quantinuum provider](xref:microsoft.quantum.providers.quantinuum) | Base, Adaptive RI                           |
| [Rigetti provider](xref:microsoft.quantum.providers.rigetti)       | Base                                        |
| [Pasqal provider](xref:microsoft.quantum.providers.pasqal)         | Not applicable. Pasqal uses Pulser instead of QIR. |

Make sure your program also meets the selected target's gate and output requirements.

## Target profile details

The following sections explain what each profile supports.

### Base QIR profile

The Base QIR target profile is the most restrictive profile. The Base profile doesn't support branches or loops that depend on qubit measurement results. For example, your program can repeat a gate a fixed number of times, but it can't use a measurement result to decide which gate to apply or when to stop a loop. If your quantum hardware target can't perform mid-circuit measurements, then you probably need to use the base profile.

#### Limitations on Q# programs with the Base profile

The Base target profile runs many kinds of Q# programs. The main constraint is that Q# programs can't do logical comparisons with `Result` type values from measurement operations.

For example, you can't run the following `FlipQubitOnZero` operation on a Base target because the program has an `if` statement that uses a measurement result.

```qsharp
    @EntryPoint(Base)
    operation FlipQubitOnZero() : Unit {
        use q = Qubit();
        if M(q) == Zero {
            X(q);
        }
    }
```

### Adaptive RI QIR profile

The Adaptive RI profile supports branches and integer calculations that depend on qubit measurement results. For example, your program can use a measurement result to decide whether to apply a gate or to update an integer counter.

The following Q# program runs on an Adaptive RI target.

```qsharp
@EntryPoint(Adaptive_RI)
operation Main() : Result {
    use q = Qubit();
    H(q);
    if M(q) == One {
        X(q);
    }
    return M(q);
}
```

### Adaptive RIF QIR profile

The Adaptive RIF profile supports everything in Adaptive RI, plus floating-point calculations that depend on qubit measurement results.

For example, the following Q# program runs on an Adaptive RIF target.

```qsharp
@EntryPoint(Adaptive_RIF)
operation DynamicFloat() : Double {
    use q = Qubit();
    H(q);
    mutable f = 0.0;
    if M(q) == One {
        f = 0.5;
    }
    Reset(q);
    return f;
}
```

Azure Quantum doesn't have Adaptive RIF targets yet, but you can run Adaptive RIF programs on the local QDK simulators. For more information on simulators in the QDK, see [Overview of quantum simulators in the QDK](xref:microsoft.quantum.overview.qdk-simulators).

### Adaptive QIR profile

The Adaptive target profile has the same capabilities as the Adaptive RIF profile and also supports programs that use loops based on measurement results. Adaptive programs can use loops with a set number of iterations and repeat-until-success (RUS) loops.

Azure Quantum doesn't have Adaptive targets yet, but you can run Adaptive programs on the local QDK simulators. For more information on simulators in the QDK, see [Overview of quantum simulators in the QDK](xref:microsoft.quantum.overview.qdk-simulators).

### Unrestricted profile

The Unrestricted profile supports local Q# and OpenQASM simulation, and Qiskit programs that use the QDK's Q# simulator backend. It doesn't support QIR generation. If your workflow compiles a program to QIR, choose a different profile, even for local simulation.

## Set a target profile in the QDK

Before you compile a quantum program to QIR, choose a profile that your target supports. The way you set the profile depends on your quantum language or framework.

When you submit a Q# or OpenQASM program with the QDK extension for Visual Studio Code (VS Code), the extension uses the selected target's profile if your program doesn't specify one.

The following table lists the values for Q# project settings, Q# attributes, OpenQASM profile declarations, and Python APIs.

| Target profile | Q# project value | Q# and OpenQASM value | Python value                 |
|----------------|------------------|-----------------------|------------------------------|
| Base           | `"base"`         | `Base`                | `TargetProfile.Base`         |
| Adaptive RI    | `"adaptive_ri"`  | `Adaptive_RI`         | `TargetProfile.Adaptive_RI`  |
| Adaptive RIF   | `"adaptive_rif"` | `Adaptive_RIF`        | `TargetProfile.Adaptive_RIF` |
| Adaptive       | `"adaptive"`     | `Adaptive`            | `TargetProfile.Adaptive`     |
| Unrestricted   | `"unrestricted"` | `Unrestricted`        | `TargetProfile.Unrestricted` |

Select the tab for your quantum language or framework. Some QDK integrations choose a profile internally instead of exposing a setting.

### [Q#](#tab/qsharp)

When you run Q# programs locally, the QDK uses the Unrestricted profile by default. Use one of the following methods to set a different profile.

#### Q# project in VS Code

In the QDK extension for VS Code, set the `targetProfile` property in your project's `qsharp.json` file. This example sets the Base profile.

```json
{
  "targetProfile": "base"
}
```

To use a different profile, replace `"base"` with its Q# project value from the table. Keep any other properties in your project's manifest.

#### Standalone Q# file in VS Code

If your `.qs` file isn't part of a Q# project, set the profile with the `@EntryPoint` attribute in the QDK extension for VS Code. Place the attribute before the entry point operation. This example sets the Base profile.

```qsharp
@EntryPoint(Base)
operation Main() : Result {
    use q = Qubit();
    H(q);
    return M(q);
}
```

To use a different profile, replace `Base` with its Q# and OpenQASM value from the table.

#### Q# from Python

Call the `init` function with the `target_profile` argument. This example sets the Base profile.

```python
from qdk import init, TargetProfile

init(target_profile=TargetProfile.Base)
```

To use a different profile, replace `TargetProfile.Base` with its Python value from the table.

To get the profile from an Azure Quantum target name, pass the target name to the `init` function's `target_name` argument instead. The `target_name` argument recognizes target names from IonQ, Rigetti, and Quantinuum.

### [OpenQASM](#tab/openqasm)

Set the profile in your OpenQASM source code or pass it to the QDK's OpenQASM compiler from Python.

#### OpenQASM source in VS Code

Add the QDK-specific `#pragma qdk.qir.profile` declaration to your OpenQASM file. This example sets the Base profile.

```qasm
OPENQASM 3.0;
include "stdgates.inc";
#pragma qdk.qir.profile Base
qubit q;
bit result;
h q;
result = measure q;
```

To use a different profile, replace `Base` in the declaration with its Q# and OpenQASM value from the table.

#### OpenQASM from Python

Pass the profile to the `compile` function with the `target_profile` argument. This example compiles an OpenQASM program to QIR with the Base profile.

```python
from qdk import TargetProfile
from qdk.openqasm import compile

source = """
OPENQASM 3.0;
include "stdgates.inc";
qubit q;
bit result;
h q;
result = measure q;
"""

program = compile(source, target_profile=TargetProfile.Base)
```

To use a different profile, replace `TargetProfile.Base` with its Python value from the table. To generate QIR, use a profile other than Unrestricted.

### [Qiskit](#tab/qiskit)

Set the profile on the QDK backend that you use with Qiskit. To use this approach, install the QDK Python package with the `qiskit` extra.

Pass the `target_profile` argument when you create the backend. This example sets the Base profile on the QDK's Q# simulator backend.

```python
from qdk import TargetProfile
from qdk.qiskit import QSharpBackend

backend = QSharpBackend(target_profile=TargetProfile.Base)
```

To use a different profile, replace `TargetProfile.Base` with its Python value from the table. The Q# simulator backend uses Unrestricted by default, so select a different profile before you generate QIR.

---
