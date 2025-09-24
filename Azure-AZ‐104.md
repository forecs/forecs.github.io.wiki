### tenant root management group
Each directory is given a single top-level management group called the "Root" management group. This root management group is built into the hierarchy to have all management groups and subscriptions fold up to it. This root management group allows for global policies and Azure role assignments to be applied at the directory level. The Azure AD Global Administrator needs to elevate themselves to the User Access Administrator role of this root group initially. After elevating access, the administrator can assign any Azure role to other directory users or groups to manage the hierarchy. As administrator, you can assign your own account as owner of the root management group.



### (Custom data)[https://docs.microsoft.com/en-us/azure/virtual-machines/custom-data]/user data/cloud-init 


Custom data is made available to the VM during first startup or setup, which is called provisioning. Provisioning is the process where VM creation parameters (for example, host name, username, password, certificates, custom data, and keys) are made available to the VM. A provisioning agent, such as the [Linux Agent](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/agent-linux) or [cloud-init](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/using-cloud-init#troubleshooting-cloud-init), processes those parameters.

```code
az vm create \
  --resource-group myResourceGroup \
  --name myVM \
  --image Ubuntu2204 \
  --custom-data cloud-init.txt \
  --generate-ssh-keys
```

On Linux operating systems, custom data is passed to the VM via the ovf-env.xml file. That file is copied to the /var/lib/waagent directory during provisioning with cloud-init or Linux agent. 

### Delta Sync
By default every 30 minutes a synchronization cycle is run. If you have modified the synchronization cycle you will need to make sure that a synchronization cycle is run at least once every 7 days.

1. A delta sync needs to happen within 7 days from the last delta sync.
2. A delta sync (following a full sync) needs to happen within 7 days from the time the last full sync completed.

- manually run a sync cycle, run Start-ADSyncSyncCycle -PolicyType Delta.

- To initiate a full sync cycle, run Start-ADSyncSyncCycle -PolicyType Initial


### (availability set)[https://docs.microsoft.com/en-us/azure/virtual-machines/availability-set-overview]
https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/restart-resize-error-troubleshooting#issue-error-when-resizing-an-existing-vm

- Symptom
The request to resize the VM has to be attempted at the original cluster that hosts the cloud service. However, the cluster does not support the requested VM size.

- Resolution
1. Retry the request using a smaller VM size.

2. If the size of the requested VM cannot be changed：

- Stop all the VMs in the availability set.

Click Resource groups > your resource group > Resources > your availability set > Virtual Machines > your virtual machine > Stop.
- resize VM and start the resized VM, then start each of the stopped VMs.

Cause
If the VM you wish to resize is part of an availability set, then you must stop all VMs in the availability set before changing the size of any VM in the availability set. The reason all VMs in the availability set must be stopped before performing the resize operation to a size that requires different hardware is that all running VMs in the availability set must be using the same physical hardware cluster. Therefore, if a change of physical hardware cluster is required to change the VM size then all VMs must be first stopped and then restarted one-by-one to a different physical hardware clusters.

- platformFaultDomainCount: the number of fault domains.
In Azure, the maximum value for platformFaultDomainCount is 3. This means that an availability set can have up to 3 fault domains. The minimum value for platformFaultDomainCount is 1.
- platformUpdateDomainCount: the number of update domains within an availability set.
Maximum is 20.


Azure Files Supported authentication scenarios [link](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-active-directory-overview#how-it-works)
You can enable identity-based authentication over SMB using one of three identity sources: On-premises Active Directory Domain Services (AD DS), Microsoft Entra Domain Services, or Microsoft Entra Kerberos (hybrid identities only). You can only use one identity source for file access authentication per storage account, and it applies to all file shares in the account.

On-premises AD DS: On-premises AD DS clients and virtual machines (VMs) can access Azure file shares with on-premises Active Directory credentials. The on-premises AD DS environment must be [synced to Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-roadmap) using either the on-premises [Microsoft Entra Connect](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect) application or [Microsoft Entra Connect cloud sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync), a lightweight agent that can be installed from the Microsoft Entra Admin Center. To use this authentication method, your client must be domain-joined or have unimpeded network connectivity to your AD DS. See the [full list of prerequisites](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-ad-ds-overview#prerequisites).

Microsoft Entra Kerberos for hybrid identities: You can use Microsoft Entra ID to authenticate [hybrid user identities](https://learn.microsoft.com/en-us/azure/active-directory/hybrid/whatis-hybrid-identity), allowing end users to access Azure file shares without requiring network connectivity to domain controllers. This option requires an existing AD DS deployment, which is then synced to your Microsoft Entra tenant so that Microsoft Entra ID can authenticate your hybrid identities. Cloud-only identities aren't currently supported using this method. See the [full list of prerequisites](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable#prerequisites).

Microsoft Entra Domain Services: Cloud-based VMs that are joined to Microsoft Entra Domain Services can access Azure file shares with Microsoft Entra credentials. In this solution, Microsoft Entra ID runs a traditional Windows Server AD domain that is a child of the customer's Microsoft Entra tenant. Microsoft Entra Domain Services is currently the only option for authenticating cloud-only identities. See the [full list of prerequisites](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-domain-services-enable#prerequisites).


### Enable Active Directory Domain Services authentication for Azure file shares [link](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-ad-ds-enable)
To register your storage account with AD DS, you create a computer account (or service logon account) representing it in your AD DS. Think of this process as if it were like creating an account representing an on-premises Windows file server in your AD DS. Either a [computer account](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/active-directory-accounts#manage-default-local-accounts-in-active-directory) (default) or [service logon account](https://learn.microsoft.com/en-us/windows/win32/ad/about-service-logon-accounts) that has already been created with SPN/UPN such as "cifs/your-storage-account-name-here.file.core.windows.net".

### join Azure windows vm in Entra Domain Services [link](https://learn.microsoft.com/en-us/entra/identity/domain-services/join-windows-vm)
Provide credentials for a user that's a part of the managed domain. The account must be part of the managed domain or Microsoft Entra tenant - accounts from external directories associated with your Microsoft Entra tenant can't correctly authenticate during the domain-join process.

Account credentials can be specified in one of the following ways:

- UPN format (recommended) - Enter the user principal name (UPN) suffix for the user account, as configured in Microsoft Entra ID. For example, the UPN suffix of the user contosoadmin would be contosoadmin@aaddscontoso.onmicrosoft.com.
- SAMAccountName format - Enter the account name in the SAMAccountName format. For example, the SAMAccountName of user contosoadmin would be AADDSCONTOSO\contosoadmin.

### Point-to-Site (P2S) VPN + VNet Peering setup with Gateway Transit enabled. [link](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-point-to-site-routing)
- Deploy VPN Gateway only in VNetA.
- Enable “Allow gateway transit” in VNetA → VNetB peering.
- Enable “Use remote gateway” in VNetB → VNetA peering.
- P2S clients connected to VNetA will then reach both VNetA + VNetB.

```code
$SpokeRG = "SpokeRG1"
$SpokeRM = "Spoke-RM"
$HubRG   = "HubRG1"
$HubRM   = "Hub-RM"

$spokermvnet = Get-AzVirtualNetwork -Name $SpokeRM -ResourceGroup $SpokeRG
$hubrmvnet   = Get-AzVirtualNetwork -Name $HubRM -ResourceGroup $HubRG

Add-AzVirtualNetworkPeering `
  -Name SpokeRMtoHubRM `
  -VirtualNetwork $spokermvnet `
  -RemoteVirtualNetworkId $hubrmvnet.Id `
  -UseRemoteGateways

Add-AzVirtualNetworkPeering `
  -Name HubRMToSpokeRM `
  -VirtualNetwork $hubrmvnet `
  -RemoteVirtualNetworkId $spokermvnet.Id `
  -AllowGatewayTransit
```

### ILB floating Ip for SQL Server listener
https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/availability-group-load-balancer-portal-configure?view=azuresql

### Entra tenant和Azure subscription是什么关系？[link](https://learn.microsoft.com/en-us/entra/fundamentals/how-subscriptions-associated-directory)
Entra tenant = 身份和权限的家
Azure subscription = 资源和计费的家
多个subscription可以挂在一个tenant下，但一个subscription一次只能属于一个tenant。


### Kusto 语句
search：在指定的数据表中执行全文搜索。
project = 类似SQL里的select，用于选择/重命名/计算列

功能类似 SQL SELECT
```code
Event
| where EventLevelName in ("Error", "Warning")
| project TimeGenerated, Computer, EventID, RenderedDescription
| order by TimeGenerated desc

1. Event | search "error"
2. Event | where EventType == "error"
3. search in (Event) "error"
```


### Private Link Service 和 Private Endpoint。

简单来说，它们的区别在于**方向**和**角色**：

*   **Private Endpoint (私有终结点)**：是**消费者（Client）**。它是你**连接到服务**的网络接口。
*   **Private Link Service (私有链接服务)**：是**提供者（Server）**。它是你**创建并暴露的服务**。

下图展示了Private Endpoint与Private Link Service在网络流量中的不同角色与流向：

```mermaid
flowchart TD
    subgraph YourVNetA [消费者虚拟网络]
        A[Workload VM]<-->B[Private Endpoint<br>消费者组件]
    end

    B-- 私有流量流向 -->C((Azure Backbone<br>Microsoft Network))

    C-- 私有流量流向 -->D

    subgraph YourVNetB [提供者虚拟网络]
        D[Private Link Service<br>提供者组件]<-->E[Your Custom Service<br>e.g., App on VM, ILB]
    end

    F[Azure PaaS Service<br>e.g., Storage, SQL]<-->G[Azure Hosted<br>Private Endpoint]

    B-- 私有流量流向 -->G
```

---

#### 工作原理 (How It Works)

| | Private Endpoint (私有终结点) | Private Link Service (私有链接服务) |
| :--- | :--- | :--- |
| **流量方向** | **入站 (Inbound)**：从你的VNet到服务。但它本身是接收流量的端点。 | **出站 (Outbound)**：接收从Private Endpoint来的流量，并将其转发给你的后端服务。 |
| **网络连接** | 在你的**VNet内部**创建一个连接到特定Azure服务或你的Private Link Service的入口点。 | 在你服务的VNet中**暴露一个服务**，供其他VNet中的Private Endpoint消费。 |
| **DNS解析** | 关键一步。配置私有DNS区域，使服务的公共URL（如`mystorage.blob.core.windows.net`）解析为Private Endpoint的**私有IP**，而不是公共IP。 | 通常与一个标准域名（如`myawesome service.region.cloudapp.azure.com`）关联，但消费者会使用你的别名。 |

#### 3. 主要用途 (Primary Use Cases)

| | Private Endpoint (私有终结点) | Private Link Service (私有链接服务) |
| :--- | :--- | :--- |
| **用于什么** | 安全地访问**Azure PaaS服务**（如Storage, SQL DB, Cosmos DB）和**其他用户创建的Private Link Service**。 | 将你**自己构建的服务**（运行在VM、AKS、负载均衡器后）变成一项“PaaS式”服务，供其他VNet安全消费。 |
| **示例** | 让你VNet中的VM通过私有IP `10.1.0.10` 访问存储账户，而不是走公网。 | 公司A在Azure上构建了一个SaaS API。公司B想通过Private Link安全访问它，而无需公网暴露。 |

#### 4. 配置与实现 (Implementation)

| | Private Endpoint (私有终结点) | Private Link Service (私有链接服务) |
| :--- | :--- | :--- |
| **创建在哪里** | 创建在**消费者的VNet**中。 | 创建在**提供者的VNet**中（与你服务的后端实例在同一网络）。 |
| **关联资源** | 创建时需要关联到目标资源，可以是：<br>1.  **Azure PaaS资源**（平台即服务）<br>2.  **Private Link Service**（其他用户的自定义服务） | 创建时需要关联到一个**标准负载均衡器（Standard Load Balancer）** 的后端池，该池后面是你的应用VM或集群。 |
| **审批流程** | 如果连接的是Azure PaaS，通常自动批准。如果连接的是他人的Private Link Service，可能需要服务所有者**手动批准**。 | 你可以控制是否需要**手动批准**每一个连接你服务的Private Endpoint请求，这提供了访问管理的安全性。 |

**一个简单的数据流例子：**
公司B的VNet中的VM -> 公司B的**Private Endpoint** (IP: 10.2.0.10) -> 通过Microsoft骨干网 -> 公司A的VNet中的**Private Link Service** -> 公司A的负载均衡器 -> 公司A的后端应用VM。