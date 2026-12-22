---
title: Authenticate by using access keys in Azure Quantum
description: Enable, disable, get, and regenerate access keys and connection strings for your Azure Quantum workspace by using the Azure portal or Azure CLI.
author: azure-quantum-content
ms.author: quantumdocwriters
ms.date: 12/21/2026
ms.topic: how-to
ms.service: azure-quantum
ms.subservice: core
no-loc: ["Azure Quantum", "Azure portal", "Azure CLI", "Microsoft Entra ID"]
ai-usage: ai-assisted
uid: microsoft.quantum.how-to.manage-access-keys
# Customer intent: As a workspace owner, I want to manage the access keys for my Azure Quantum workspace so that I control who can connect by using a connection string.
ms.custom:
  - devx-track-azurecli
---

# Authenticate in your workspace by using an access key

Access keys let users and apps connect to your Azure Quantum workspace by using a connection string instead of a Microsoft Entra ID account. Each workspace has a primary key and a secondary key, and each key has its own connection string. A connection string includes an access key and the details that identify your workspace, such as the subscription ID, resource group, and workspace name.

This article shows how to enable, disable, get, and regenerate access keys in the Azure portal or by using the Azure CLI. To connect to your workspace by using a connection string, see [Connect to your Azure Quantum workspace](xref:microsoft.quantum.how-to.connect-workspace#connect-by-using-a-connection-string).

> [!WARNING]
> Don't store access keys or connection strings in clear text. Store them in an encrypted format, or migrate your apps to Microsoft Entra ID authentication for your Azure Quantum workspace.

## Prerequisites

- An Azure account with an active subscription. If you don't have an Azure account, register for free and sign up for a [pay-as-you-go subscription](https://azure.microsoft.com/pricing/purchase-options/pay-as-you-go).
- An Azure Quantum workspace. If you don't have a workspace, see [Create an Azure Quantum workspace](xref:microsoft.quantum.how-to.workspace).
- To use the Azure CLI:
  - The latest version of the Azure CLI. For installation instructions, see [Install the Azure CLI on Windows](/cli/azure/install-azure-cli-windows), [Install the Azure CLI on Linux](/cli/azure/install-azure-cli-linux), or [Install Azure CLI on macOS](/cli/azure/install-azure-cli-macos).
  - The latest version of the Azure CLI `quantum` extension. To install the extension and sign in to Azure, see [Manage quantum workspaces with the Azure CLI](xref:microsoft.quantum.workspaces-cli#environment-setup).
  - A default workspace. The Azure CLI commands in this article apply to your default workspace. To set your workspace as the default, run the following command. Replace *`<ResourceGroupName>`* and *`<WorkspaceName>`* with your workspace's resource group name and workspace name.

    ```azurecli
    az quantum workspace set --resource-group <ResourceGroupName> --workspace-name <WorkspaceName>
    ```

## Enable or disable access keys

Enable access keys to let users and apps connect to your workspace by using a connection string. Disable access keys when you no longer want to allow connections that use access keys.

### [Azure portal](#tab/tabid-portal)

1. Sign in to the [Azure portal](https://portal.azure.com/) and go to your Azure Quantum workspace.
1. In the service menu, expand **Operations** and select **Access Keys**.
1. Set the **Access Keys** toggle to **Enabled** or **Disabled**, and then select **Save**.

### [Azure CLI](#tab/tabid-azurecli)

To enable access keys, run the following command.

```azurecli
az quantum workspace update --enable-api-key true
```

To disable access keys, run the following command.

```azurecli
az quantum workspace update --enable-api-key false
```

***

When you disable access keys, Azure Quantum rejects requests that use an access key or connection string. To connect to your workspace, use Microsoft Entra ID authentication with your workspace parameters instead. For more information, see [Connect to your Azure Quantum workspace](xref:microsoft.quantum.how-to.connect-workspace#connect-to-your-workspace-by-using-workspace-parameters).

> [!WARNING]
> When you disable access keys, the change isn't instant. For a short time, requests that use an access key or connection string might still succeed. Azure Quantum also doesn't revoke temporary access to workspace storage that it granted earlier. For example, shared access signature (SAS) URLs for job input and output data can remain valid until they expire.

## Get your access keys and connection strings

Copy a connection string to connect to your workspace from your code or to share access with others.

### [Azure portal](#tab/tabid-portal)

1. Sign in to the [Azure portal](https://portal.azure.com/) and go to your Azure Quantum workspace.
1. In the service menu, expand **Operations** and select **Access Keys**.
1. If the **Access Keys** toggle is set to **Disabled**, set it to **Enabled** and select **Save**.
1. Select **Copy to clipboard** for the key or connection string that you want to copy.

### [Azure CLI](#tab/tabid-azurecli)

To list the access keys and connection strings for your workspace, run the following command.

```azurecli
az quantum workspace keys list
```

The output includes the primary and secondary keys and their connection strings.

***

To connect to your workspace by using a connection string, see [Connect to your Azure Quantum workspace](xref:microsoft.quantum.how-to.connect-workspace#connect-by-using-a-connection-string).

## Regenerate access keys

Regenerate a key when you think that it's compromised, or when you want to stop sharing access to your workspace. When you regenerate a key, the old key and its connection string stop working. Update any apps that use the old key with the new connection string.

> [!TIP]
> To let others use your workspace, share the secondary key and keep the primary key for your own apps. That way, when you regenerate the secondary key, your apps keep working. For more information about how to share access, see [Share access to your Azure Quantum workspace](xref:microsoft.quantum.how-to.share-access-workspace).

### [Azure portal](#tab/tabid-portal)

1. Sign in to the [Azure portal](https://portal.azure.com/) and go to your Azure Quantum workspace.
1. In the service menu, expand **Operations** and select **Access Keys**.
1. If the **Access Keys** toggle is set to **Disabled**, set it to **Enabled** and select **Save**. The portal shows the keys only when access keys are enabled.
1. Select **Regenerate Key** for **Primary Key** or **Secondary Key**.

### [Azure CLI](#tab/tabid-azurecli)

To regenerate a key, run the following command. Replace *`<KeyType>`* with `Primary` or `Secondary`. To regenerate both keys, use `Primary,Secondary`.

```azurecli
az quantum workspace keys regenerate --key-type <KeyType>
```

***

## Related content

- [Connect to your Azure Quantum workspace](xref:microsoft.quantum.how-to.connect-workspace)
- [Share access to your Azure Quantum workspace](xref:microsoft.quantum.how-to.share-access-workspace)
- [Understand Azure Quantum workspace and storage security boundaries](xref:microsoft.quantum.security.workspace-storage-boundaries)
- [Authenticate in your workspace using a service principal](xref:microsoft.quantum.optimization.authenticate-service-principal)
- [Authenticate in your workspace using a managed identity](xref:microsoft.quantum.optimization.authenticate-managed-identity)
