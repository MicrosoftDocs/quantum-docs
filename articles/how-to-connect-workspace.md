---
title: Connect to your Azure Quantum workspace
description: Learn how to connect to your Azure Quantum workspace by using a connection string or workspace parameters.
author: azure-quantum-content
ms.author: quantumdocwriters
ms.date: 12/21/2026
ms.topic: how-to
ms.service: azure-quantum
ms.subservice: qdk
no-loc: ["Azure Quantum", "Microsoft Quantum", "Microsoft Quantum Development Kit", "QDK", "Visual Studio Code", "VS Code", "Python", "Azure CLI", "Microsoft Entra ID", "Azure Key Vault", "Bash", "PowerShell", "Q#", "$$v"]
ai-usage: ai-assisted
uid: microsoft.quantum.how-to.connect-workspace
# Customer intent: As a quantum developer, I want to connect to my Azure Quantum workspace so I can submit my quantum programs to the Azure Quantum service.
ms.custom:
  - sfi-image-nochange
---

# Connect to your Azure Quantum workspace

If you have an Azure Quantum workspace, use the `qdk.azure` Python module to connect to the workspace and submit your code to run on Azure Quantum. The `qdk.azure` module provides a [`Workspace` class](xref:azure.quantum.Workspace) that represents an Azure Quantum workspace.

> [!WARNING]
> Starting January 11, 2027, Azure Quantum requires users in a Quantum workspace to have the **Quantum Workspace Data Reader** or **Quantum Workspace Data Contributor** role to view job results. The **Quantum Workspace Data Contributor** role will be required to submit jobs. To avoid interruptions to your Azure Quantum workflows, assign these roles to the appropriate users before the deadline. For more information, see [Assign data access roles for users in the workspace](xref:microsoft.quantum.how-to.workspace#assign-data-access-roles-for-users-in-the-workspace).

## Prerequisites

To connect to your workspace by using the `qdk.azure` module, you need:

- An Azure account with an active subscription. If you don't have an Azure account, register for free and sign up for a [pay-as-you-go subscription](https://azure.microsoft.com/pricing/purchase-options/pay-as-you-go).
- An Azure Quantum workspace. If you don't have a workspace, see [Create an Azure Quantum workspace](xref:microsoft.quantum.how-to.workspace).
- The latest version of the `qdk` Python package with the `azure` extra.

    ```bash
    pip install --upgrade "qdk[azure]"
    ```

If you use the Azure CLI, update to the latest version. For installation instructions, see:

- [Install the Azure CLI on Windows](/cli/azure/install-azure-cli-windows)
- [Install the Azure CLI on Linux](/cli/azure/install-azure-cli-linux)
- [Install Azure CLI on macOS](/cli/azure/install-azure-cli-macos)

## Connect by using an Azure account

Use an Azure account to connect to your Azure Quantum workspace by using the Microsoft Quantum Development Kit (QDK) extension in Visual Studio Code (VS Code).

1. Open VS Code.
1. Select **View** > **Command Palette**.
1. Enter and select **QDK: Connect to an Azure Quantum workspace**.
1. Choose **Azure account**.
1. When a VS Code message says that QDK wants to sign in, select **Allow**.
1. Select the account to use.
1. Select a tenant and subscription.

To view your Azure Quantum workspace, select the **Microsoft Quantum** icon on the Activity Bar.

:::image type="content" source="media/vscode-microsoft-quantum-panel-icon.png" alt-text="Screenshot of the Microsoft Quantum panel icon on the Activity Bar in Visual Studio Code.":::

## Connect by using a connection string

> [!NOTE]
> Connection strings are less secure than an Azure account.

Use a connection string to specify the connection parameters for an Azure Quantum workspace. Connection strings are useful when:

- You want to share access to your workspace with others who don't have an Azure account.
- You want to share access to your workspace with others for a limited time.
- You can't use Microsoft Entra ID because of company policies.

To copy a connection string from the Azure portal or list it by using the Azure CLI, see [Authenticate in your workspace by using an access key](xref:microsoft.quantum.how-to.manage-access-keys#get-your-access-keys-and-connection-strings).

> [!WARNING]
> Storing your account access keys or connection strings in clear text is a security risk. Store your account keys in an encrypted format, or migrate your apps to use Microsoft Entra authorization for your Azure Quantum workspace.

### Use the connection string to access your Azure Quantum workspace

Use the connection string you copied to connect to your Azure Quantum workspace by using the `qdk.azure` module or the QDK extension in VS Code.

#### [Python](#tab/tabid-python1)

To connect to your Azure Quantum workspace, choose one of the following methods.

- Use the `from_connection_string` method to create a `Workspace` object.

    ```python
    from qdk.azure import Workspace 
    
    connection_string = "<ConnectionString>" # Replace with your connection string
    workspace = Workspace.from_connection_string(connection_string) 
    
    print(workspace.get_targets())
    ```

- Store your connection string in the `AZURE_QUANTUM_CONNECTION_STRING` environment variable, and then create a `Workspace` object without arguments. This option keeps the connection string out of your code.

    In the terminal where you run your Python code, set the environment variable. Replace *`<ConnectionString>`* with your connection string. In Bash, run the following command.

    ```bash
    export AZURE_QUANTUM_CONNECTION_STRING="<ConnectionString>"
    ```

    In PowerShell, run the following command.

    ```powershell
    $env:AZURE_QUANTUM_CONNECTION_STRING = "<ConnectionString>"
    ```

    > [!NOTE]
    > Your shell might save these commands, including the connection string, in its history file. To avoid clear-text copies, store the connection string in a secret store, such as Azure Key Vault. For more information, see [About Azure Key Vault](/azure/key-vault/general/overview).

    From the same terminal, run your Python code.

    ```python
    from qdk.azure import Workspace

    workspace = Workspace()
    print(workspace.get_targets())
    ```

#### [VS Code](#tab/tabid-vscode1)

1. Open VS Code.
1. Select **View** > **Command Palette**.
1. Enter and select **QDK: Connect to an Azure Quantum workspace**.
1. Choose **Connection string**.
1. Enter the connection string that you copied from the Azure portal.

To view your Azure Quantum workspace, select the **Microsoft Quantum** icon on the Activity Bar.

:::image type="content" source="media/vscode-microsoft-quantum-panel-icon.png" alt-text="Screenshot of Microsoft Quantum panel icon.":::

***

For more information about how to work with keys, see [Authenticate in your workspace by using an access key](xref:microsoft.quantum.how-to.manage-access-keys).

> [!IMPORTANT]
> If you disable access keys for your workspace, you can't connect by using connection strings. Use workspace parameters instead.

## Connect to your workspace by using workspace parameters

Every Azure Quantum workspace has a unique set of parameters that you use to connect to the workspace.

| Parameter         | Description                                           | Use when you connect by using |
|-------------------|-------------------------------------------------------|-------------------------------|
| `subscription_id` | The Azure subscription ID.                            | Azure CLI                     |
| `resource_group`  | The Azure resource group name.                        | Azure CLI                     |
| `name`            | The name of your Azure Quantum workspace.             | Azure CLI                     |
| `resource_id`     | The Azure resource ID of the Azure Quantum workspace. | Python                        |

To find your workspace parameters, follow these steps:

1. Sign in to the [Azure portal](https://portal.azure.com/).
1. Go to your Azure Quantum workspace.
1. From your workspace panel, select **Overview**.
1. Expand the **Essentials** dropdown.
1. Copy the parameters from their corresponding fields.

> [!NOTE]
> Ensure that you sign in to the correct tenant before you connect to your workspace. For more information about tenants, see [How to manage Azure subscriptions with the Azure CLI](/cli/azure/manage-azure-subscriptions-azure-cli#change-the-active-tenant).

### Use workspace parameters to connect to your Azure Quantum workspace

To stay signed in when you run your Python scripts, open a terminal and run the following Azure CLI command to set the subscription for your workspace. Replace *`<subscriptionId>`* with your subscription ID.

```azurecli
az account set --subscription <subscriptionId>
```

Use your workspace parameters to connect to your Azure Quantum workspace through the `qdk.azure` module or the Azure CLI.

#### [Python](#tab/tabid-python)

To connect to your Azure Quantum workspace, choose one of the following options.

- Specify the resource ID (recommended):

    ```python
    from qdk.azure import Workspace 
    
    workspace = Workspace(resource_id="") # Add the resource ID of your workspace
    ```

- Specify the subscription ID, resource group, and workspace name:

    ```python
    from qdk.azure import Workspace 
    
    workspace = Workspace(  
        subscription_id="", # Add the subscription ID of your workspace
        resource_group="", # Add the resource group of your workspace
        name="" # Add the name of your workspace
        )
    ```

- Specify only the workspace name. This option might fail if you have multiple workspaces with the same name in the same tenant.

    ```python
    from qdk.azure import Workspace 
    workspace = Workspace(name="") # Add the name of your workspace
    ```

#### [Azure CLI](#tab/tabid-azurecli)

Use the Azure CLI to connect to your workspace. For more information, see [Manage quantum workspaces with the Azure CLI](xref:microsoft.quantum.workspaces-cli).

1. To sign in to your Azure account, run the `az login` command.

    ```azurecli
    az login
    ```

1. Set the subscription that you want to use. Replace `SubscriptionName` with your subscription name. You can also use the subscription ID instead of the subscription name.

    ```azurecli
    az account set --subscription <SubscriptionName>
    ```

1. Set the workspace that you want to use. Replace *`<ResourceGroupName>`* and *`<WorkspaceName>`* with your workspace's resource group name and workspace name.

    ```azurecli
    az quantum workspace set --resource-group <ResourceGroupName> --workspace-name <WorkspaceName>
    ```

***

## Related content

- [Manage quantum workspaces with the Azure CLI](xref:microsoft.quantum.workspaces-cli)
- [Share access to your Azure Quantum workspace](xref:microsoft.quantum.how-to.share-access-workspace)
- [Manage quantum workspaces using Bicep](xref:microsoft.quantum.workspaces-arm)
- [Authenticate in your workspace using a service principal](xref:microsoft.quantum.optimization.authenticate-service-principal)
- [Authenticate in your workspace using a managed identity](xref:microsoft.quantum.optimization.authenticate-managed-identity)
