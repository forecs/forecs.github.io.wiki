First Attempt 2025/8/4
Passing Score:  700
Score:  551

Second Attempt: 2025/9/13
Score: 811

Design identity, governance, and monitoring solutions (25–30%)
Design data storage solutions (20–25%)
Design business continuity solutions (15–20%)
Design infrastructure solutions (30–35%)

Exam performance was weakest in the following skill areas:
- Design a solution for backup and disaster recovery
- Design an application architecture
- Design data integration



Azure Service Health helps user find out about problems with the Azure platform itself as well as upcoming maintenance events. You can even create alerts so you'll be notified of both planned and unplanned outages.

A much more sophisticated option is Azure Machine Learning Services, which gives you full control over every stage of the machine learning process. You can use any Python-based machine learning framework, such as TensorFlow or PyTorch, train models using services such as Azure Databricks, and deploy models using services such as Azure Kubernetes Service. Azure Machine Learning Services is usually the best solution when you need to build your own custom artificial intelligence application.

Azure Databricks runs Spark as well, but it's more user-friendly and easier to manage than HDInsight. 

A resource group holds related resources for an Azure solution. It can include all the resources for the solution, not mandatory to located in the same AZ or Region.

Feature | Azure Policy | Azure Blueprints
-- | -- | --
Purpose | Enforce governance rules | Deploy standardized environments
Scope | Individual or grouped policies | Bundled artifacts (policies, RBAC, templates)
Deployment Target | Resources within subscriptions | Entire subscriptions
Versioning | ❌ Not supported | ✅ Supported
Resource Locking | ❌ Not supported | ✅ Can lock resources
Use Case | Ensure compliance with rules | Set up consistent environments across teams

Azure Policy 
Purpose: Enforce governance rules across Azure resources.

Key Features:
Define and enforce rules (e.g., allowed VM sizes, regions, tag requirements).
Audit, deny, or remediate non-compliant resources.
Supports initiative definitions (grouping multiple policies).
Integrated with Azure Resource Manager and Compliance Dashboard.
Use Case: Ensure resources comply with organizational standards automatically.
Can assign policy to subscription, management group(多个订阅的集合） and resource group.

Subscription: The subscription where policy is defined and resources within that subscription can be assigned the policy definition.
Management group: The management group where the policy is defined and resources within child management groups and child subscriptions can be assigned the policy definition. If you plan to apply the policy definition to several subscriptions, the location must be a management group that contains each subscription.

Azure Blueprints
Purpose: Package and deploy a set of governance artifacts as a repeatable template.
A blueprint is a collection of Azure Resource Manager templates plus a few other details, such as policies and user permissions.
Azure Blueprints allow you to manage and monitor the deployed resources over time, whereas ARM templates are a one-time deployment tool that does not maintain a connection to the resources after deployment.

Key Features:

Combines Azure Policy, Role-Based Access Control (RBAC), Resource Groups, and ARM templates.
Enables environment setup at scale (e.g., for dev/test/prod).
Supports versioning and locking of blueprint assignments.
Ideal for standardized deployments across subscriptions.

## VNet peering vs VPN Gateway

Connecting via VNet peering would require a router to be deployed in the central hub VNet, but this is not required for VNG connections.
VNet peering works both across separate tenants and subscriptions.
Hostname resolution is not possible for VMs connecting from different VNets through a peering connection. Azure DNS is required for these VMs to connect. However, name resolution is possible through a VNG connection.
VNets must be connected via Global VNet Peering.


## [block blobs, append blobs, and page blobs](https://learn.microsoft.com/en-us/rest/api/storageservices/understanding-block-blobs--append-blobs--and-page-blobs)

Feature | Block Blob | Append Blob | Page Blob
-- | -- | -- | --
Max Size | ~190.7 TiB | 5 TiB | 8 TiB
Structure | Blocks | Append-only blocks | 512-byte pages
Access Pattern | Sequential read/write | Append-only | Random read/write
Archive Tier Support | ✅ Yes | ❌ No | ❌ No
Best Use Case | Media, backups | Logs, telemetry | VHDs, databases


## To create an Azure Data Lake (gen 2):

- Create an Azure Data Storage account specifying to use a hierarchical namespace (second tab)
- Add a file system to the Data Lake
- Add folders in the file system for the year, month, day, and hour
The hierarchical namespace specifies the Data Lake (Gen 2) as the object to be created. When the Data Lake is created, the normal options for the storage account (blob, table and so on) are replaced by a file system. Within the file system, the naming of the folders allows the system to decide how to scan and process, similar to a where clause in SQL, within other systems. 

## Entra PIM
Microsoft Entra Privileged Identity Management (PIM) will allow you to solve these problems by implementing resource-specific authorization rather than hierarchically-inherited authorization. It also allows you to assign 'just-in-time' access, with a set expiration, rather than permanent access.

Learn more: 
https://docs.microsoft.com/en-us/azure/active-directory/privileged-identity-management/pim-resource-roles-eligible-visibility#azure-resource-role-approval-workflow

## Redundancy in a secondary region
With GRS or GZRS, the data in the secondary region isn't available for read or write access unless there's a failover to the secondary region. For read access to the secondary region, configure your storage account to use read-access geo-redundant storage (RA-GRS) or read-access geo-zone-redundant storage (RA-GZRS).


## Cosmos DB
Azure Cosmos DB offers [multiple database APIs](https://learn.microsoft.com/en-us/azure/cosmos-db/choose-api), which include NoSQL, MongoDB, PostgreSQL, Cassandra, Gremlin, and Table. These APIs allow your applications to treat Azure Cosmos DB as if it were various other databases technologies. Azure Cosmos DB with multi-region writes is a globally distributed database service. It allows you to read and write data (with automatic failover) in the region closest to the users, providing both low latency and high availability. 

## PIM(
1. 配置 PIM（Privileged Identity Management）

打开 Microsoft Entra 管理中心。

进入 Identity Governance > Privileged Identity Management。

在 Azure AD roles 中选择需要管控的角色（如全局管理员、用户管理员）。

点击 Assignments，把用户改为 Eligible（合格用户），而不是 Active（永久激活）。

配置角色设置：激活时长（例如 4 小时）、是否需要审批（选择审批人）、是否要求 MFA。

2. 配置 Conditional Access（条件式存取）

在 Entra 管理中心，进入 Security > Conditional Access。

点击 新建策略（New policy）。

分配对象：用户/组（可以选 PIM 管理员、关键部门用户）、应用（如 Exchange Online、SharePoint、财务系统）。
条件（Conditions）：位置、登录风险：高风险时阻止或强制 MFA。
访问控制（Grant）：阻止访问，或要求 MFA、要求合规设备、要求混合 AD 加入设备等。
会话控制（Session controls）：限制下载、限制持久会话时长。


## Identity & monitor
Azure App proxy for connecting without vpn and Enterprise App for SSO.
Azure AD enterprise applications are essentially app registrations in Azure AD for cloud-based and on-premises applications. This is where we can manage authentication requirements and assign user access.
https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application

Azure Entra App registration
Once App1 is registered in Azure AD and configured for SSO, users who are already signed in to their Azure AD account can access the application without being prompted for authentication again.

(IP flow verify)[https://learn.microsoft.com/en-us/azure/network-watcher/ip-flow-verify-overview] is a feature in Azure Network Watcher that you can use to check if a packet is allowed or denied to or from an Azure virtual machine based on the configured security and admin rules. 

Event Hub vs Event Grid https://learn.microsoft.com/en-us/azure/service-bus-messaging/compare-messaging-services
Choose between Azure messaging services - Event Grid, Event Hubs, and Service Bus
Event Grid: Message Queueing Telemetry Transport (MQTT) and HTTP protocols. Need programming for status change.
Event Hubs: streaming platform and event ingestion service from various data sources. 
high-value messages that can't be lost or duplicated, order processing, reliable asynchronous message delivery that requires polling.

With an event hub, you can stream logs to non-Microsoft SIEM tools.
with logs sending to Azure Monitor logs, you can query with Log Analytics and set up Workbooks for further analysis and alerting.

Azure B2B
Guest accounts in Azure AD (Azure B2B Collaboration): This allows external users (in this case, Fabrikam developers) to access resources in Contoso's Azure AD tenant using their existing credentials. The guest users can then be assigned the necessary roles (e.g., Contributor) to access the resource group.

Entitlement management uses [Microsoft Entra business-to-business (B2B)](https://learn.microsoft.com/en-us/entra/external-id/what-is-b2b) to share access so you can collaborate with people outside your organization. With Microsoft Entra B2B, external users authenticate to their home directory, but have a representation in your directory. The representation in your directory enables the user to be assigned access to your resources.

## API management
in the context of access to APIs: https://learn.microsoft.com/en-us/azure/api-management/authentication-authorization-overview

- Authentication - The process of verifying the identity of a user or app that accesses the API. Authentication may be done through credentials such as username and password, a certificate, or through single sign-on (SSO) or other methods.

- Authorization - The process of determining whether a user or app has permission to access a particular API, often through a token-based protocol such as OAuth 2.0.

Authorization workflow
A user or application acquires a token from Microsoft Entra ID with permissions that grant access to the backend-app. If you use the v2 endpoint, ensure that the accessTokenAcceptedVersion property is set to 2 in the application manifest of the back end app and any client app that you configure.

The token is added in the Authorization header of API requests to API Management.

API Management validates the token by using the validate-jwt policy.

If a request doesn't have a valid token, API Management blocks it.

If a request is accompanied by a valid token, the gateway can forward the request to the API.

## Managed Identity vs Service Principal
Managed Identity: System-assigned or User-assigned（独立创建，可以给多个app或用户使用）。
Service principle: 类似on-premises里的service account。

Typical use cases where you would rely on a Service Principal is for example any other 3rd party application requiring an authentication token to connect to Azure resources.
See [https://devblogs.microsoft.com/devops/demystifying- service-principals-managed-identities/](https://devblogs.microsoft.com/devops/demystifying-service-principals-managed-identities/)

Managed Identities are in essence 100% identical in functionality and use case than Service Principals. In fact, they are actually Service Principals.What makes them different though, is: – They are always linked to an Azure Resource, not to an application or 3rd party connector – They are automatically created for you, including the credentials; big benefit here is that no one knows the credentials

When you enable a system-assigned managed identity:
- A service principal of a special type is created in Azure AD for the identity. The service principal is tied to the lifecycle of that Azure resource. When the Azure resource is deleted, Azure automatically deletes the service principal for you.
- By design, only that Azure resource can use this identity to request tokens from Azure AD.
- You authorize the managed identity to have access to one or more services.
- The name of the system-assigned service principal is always the same as the name of the Azure resource it is created for.

Workflow to create system-assigned managed identity:
1. Azure Resource Manager receives a request to enable the system-assigned managed identity on a VM.

2. Azure Resource Manager creates a service principal in Microsoft Entra ID for the identity of the VM. The service principal is created in the subscription's trusted Microsoft Entra tenant.

3. Azure Resource Manager updates the VM identity using the Azure Instance Metadata Service identity endpoint (for [Windows](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/instance-metadata-service) and [Linux](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/instance-metadata-service)), providing the endpoint with the service principal client ID and certificate.

4. After the VM has an identity, use the service principal information to grant the VM access to Azure resources. To call Azure Resource Manager, use Azure Role-Based Access Control (Azure RBAC) to assign the appropriate role to the VM service principal. To call Key Vault, grant your code access to the specific secret or key in Key Vault.

5. Your code that's running on the VM can request a token from the Azure Instance Metadata service endpoint, accessible only from within the VM: http://169.254.169.254/metadata/identity/oauth2/token

6. A call is made to Microsoft Entra ID to request an access token (as specified in step 5) by using the client ID and certificate configured in step 3. Microsoft Entra ID returns a JSON Web Token (JWT) access token.

7. Your code sends the access token on a call to a service that supports Microsoft Entra authentication.

Azure instance Metadata Service (IMDS）endpoint vs Microsoft Identity platform
 IMDS is an endpoint that allows the VM retrieve its own Token using System Managed Identity. Calling IMDS is a local call (that is, a localhost) 

RBAC vs delegated permissions
RBAC assigns permissions directly to applications, if they need to act on the user's behalf, you must use delegated permissions.

?? News Terms
- Tenant Root Group
Everything is subordinate to the Tenant Root Group so User has Contributor permissions role for Tenant Root Group can do everything within the tenant.
- Transparent Data Encryption (TDE)
if the TDE uses the system managed key, it uses a built in certificate for encryption, hence AES 256.
if the TDE uses a customer managed key, then it uses an asymmetric RSA key at 2048 or 3072, no 4096.

- user delegation SAS
- Azure Lighthouse 
To send data across tenants, you must first enable Azure Lighthouse.


The User Administrator role provides permissions to manage user accounts, including creating new users. 
The Password Administrator and Helpdesk Administrator roles provide permissions to reset user passwords.

API keys are typically stored as secrets in Azure Key Vault. The key vault can store and manage secrets like API keys, passwords, or database connection strings.

there are three ways to implement RBAC using the Microsoft identity platform:

App Roles (preferred) – using the [App Roles feature in an application](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps#declare-roles-for-an-application) using logic within the application to interpret incoming app role assignments.
Groups – using group assignments of an incoming identity using logic within the application to interpret the group assignments.
Custom Data Store – retrieve and interpret role assignments using logic within the application.

Application Insights is a feature of Azure Monitor that provides deep insights into your application. It supports synthetic transaction monitoring, which allows you to create tests that simulate user interactions with your app to monitor its availability and performance.

Log Analytics has (commitment tiers)[https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs#commitment-tiers], which can save you as much as 30 percent compared to the pay-as-you-go price. With commitment tier pricing, you can commit to buy data ingestion for a workspace, starting at 100 GB per day, at a lower price than pay-as-you-go pricing.


User delegation SAS uses Azure AD credentials to generate the SAS token, providing a higher level of security. 
Time-limited access: SAS tokens can be configured with specific start and expiry times, supporting time-limited access.


## Data
SQL Managed instance: CLR is supported, broad compatibility, DB size up to 8TB for 8 vCores, 16TB for other sizes. cross-database queries. supports User Initiated Backups and minimizes administrative effort, does not support serverless tier for automatic scaling, not support Active geo-replication. Only support 1 additional replicas.
Azure SQL Database elastic pools: Designed for managing multiple databases with variable and unpredictable usage patterns, but might require significant changes for databases using CLR.
Azure SQL Database single databases: Provides the flexibility to scale compute resources, require significant changes for databases using CLR. 
Azure SQL Database with Hyperscale:  Support multiple read-only replicas, DB size support up to 100TB, not support multi-master writes.
SQL Server 2016 on Azure virtual machines: Increases management overhead, geo-replication not supported.
Azure Synapse Analytics: is not optimized for online transaction processing (OLTP). Supports up to 128 concurrent queries.
Azure Cosmos DB: supports SQL commands, multi-master writes, and guarantees low latency read operations
(availability options based on service tiers)[https://learn.microsoft.com/en-us/azure/azure-sql/database/high-availability-sla-local-zone-redundancy?view=azuresql&tabs=azure-powershell]

Active Geo-Replication:
*Configuration: Active Geo-Replication is set up per database and supports manual failover. It allows you to create readable secondary databases in a different Azure region.
*Use Case: It’s designed as a business continuity solution, providing a way to maintain a copy of your primary database for disaster recovery purposes.
*Number of Secondaries: You can have up to four secondaries for a single primary database.
*Applicability: Active Geo-Replication is specific to Azure SQL Database.
*Failover: Manual failover is initiated by the user.

Pooled databases generally support the same [business-continuity features](https://learn.microsoft.com/en-us/azure/azure-sql/database/business-continuity-high-availability-disaster-recover-hadr-overview?view=azuresql) that are available to single databases:

Point-in-time restore: Point-in-time restore uses automatic database backups to recover a database in a pool to a specific point in time. See [Point-in-time restore](https://learn.microsoft.com/en-us/azure/azure-sql/database/recovery-using-backups?view=azuresql#point-in-time-restore).
Geo-restore: Geo-restore provides the default recovery option when a database is unavailable because of an incident in the region where the database is hosted. See [Geo-restore](https://learn.microsoft.com/en-us/azure/azure-sql/database/recovery-using-backups?view=azuresql#geo-restore).
Active geo-replication: For applications that have more aggressive recovery requirements than geo-restore can offer, configure [active geo-replication](https://learn.microsoft.com/en-us/azure/azure-sql/database/active-geo-replication-overview?view=azuresql) or a [failover group](https://learn.microsoft.com/en-us/azure/azure-sql/database/failover-group-sql-db?view=azuresql).


Service Tier:
Basic, Business Critical, Standard: These tiers do not support the serverless configuration needed for automatic scaling and per-second billing.
Hyperscale: Optimized for large databases and fast scaling, but does not support serverless auto-scaling.


Service tier | High availability model | Locally redundant availability | Zone-redundant availability
-- | -- | -- | --
General Purpose (vCore) | Remote storage | Yes | Yes
Business Critical (vCore) | Local storage | Yes | Yes
Hyperscale (vCore) | Hyperscale | Yes | Yes
Basic (DTU) | Remote storage | Yes | No
Standard (DTU) | Remote storage | Yes | No
Premium (DTU) | Local storage | Yes | Yes

vCore vs DTU
- 从DTU开始？ 如果你刚迁移上云，不确定资源需求，或者你的数据库规模较小且不那么复杂，可以从DTU模型开始。它更简单，更容易上手。

- 选择vCore？ 如果你的数据库规模很大，性能要求高且需要 predictability（可预测性），或者你需要利用Azure Hybrid Benefit节省许可费用，或者你的工作负载有“峰值+空闲”的特性（使用无服务器），那么vCore模型是不二之选。这也是微软长期来看更主推和发展的模型。


To meet the requirements of a highly available Azure SQL database with no data loss during failover and availability during a zone outage, you should use Azure SQL Database Premium. The Premium tier provides built-in support for active geo- replication, which allows you to create readable secondary replicas in different regions, ensuring the database remains available in the event of a zone outage.

Service Bus queues vs Service Bus topics
In contrast with Service Bus queues, in which each message is processed by a single consumer, topics and subscriptions provide a one-to-many form of communication, using a publish/subscribe pattern. 

??? New Terms
- Block Blob: a premium storage account type for block blobs and append blobs.
- immutable storage: While in a WORM (Write Once, Read Many) state, data can't be modified or deleted for a user-specified interval. Used in container access policy.
- apache parquet, avro, JSON
Apache Parquet: Columnar storage format optimized for read-heavy operations
Avro: row-oriented format that is suitable for streaming data.
- Azure Data Factory vs Data Studio (retired soon)
- Distributed availability group


SQL server audit logs can be stored in a particular storage account are the same region.

Azure Data Factory is a cloud-based data integration service that allows you to create, schedule, and manage data pipelines. In the case, you can create a pipeline to automatically extract data from the Azure Blob Storage, transform the data if needed, and load it into the Azure SQL Database on a monthly basis.

While a blob is in the Archive tier, it can't be read or modified. To read or download a blob in the Archive tier, you must first rehydrate it to an online tier, either Hot or Cool. Data in the Archive tier can take up to 24 hours to rehydrate, depending on the priority you specify for the rehydration operation. 
- Hot: Optimized for storing data that is accessed frequently.
- Cool: Optimized for storing data that is infrequently accessed and stored for at least 30 days.
- Archive: Optimized for storing data that is rarely accessed and stored for at least 180 days with flexible latency requirements (on the order of hours).


Hash-distributed tables are a feature of dedicated SQL pools in Azure Synapse. They allow for efficient data distribution and parallel processing, which is ideal for large-scale data ingestion from Data Lake Storage.
SQL pool can't update delta lake files only Apache Spark can do that.

Azure Data Lake Storage Gen2: supports immutable storage, providing integration with Azure HDInsight, Azure Databricks, and other Azure services. supports both Azure role-based access control (Azure RBAC) and POSIX-like access control lists (ACLs).

Azure Front Door: accelerates the delivery of static content from Azure Storage blobs.

High availability isn't supported in the burstable compute tier of Azure Database for MySQL Flexible Server. https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-high-availability#limitations

You must enable the change feed on your storage account to begin capturing and recording changes.

Ingest data into Blob Storage �-> Process and transform using Azure Data Factory �-> Load into Synapse Dedicated SQL Pool �-> Refresh OLAP model in Azure Analysis Services or Power BI Premium �-> Expose data to end users efficiently

blob snapshot is for backing up, so blob versioning will be a good choice for roll back to a previous version of File1.txt


## Part 3 Infra ( HA, disaster recovery)
Azure Traffic Manager is a DNS-based traffic load balancer. This service allows you to distribute traffic to your public facing applications across the global Azure regions.
Premium Azure file shares only support LRS and ZRS (Zone-redundant storage), Standard support 4 types (LRS/ZRS/GRS/GZRS).

"BlockBlobStorage with Premium performance and Zone-redundant storage (ZRS) replication." This configuration offers the highest possible transaction rates and the lowest possible latency due to its Premium performance tier. ZRS replication ensures availability in the event of a datacenter failure.

Scale sets does not provide redundancy if an Azure region fails.

Azure Front Door provides global load balancing, SSL Offloading and failover capabilities. It can route traffic to the closest healthy AKS cluster based on latency or priority.

When an entire Azure region is unavailable, the requests of Azure Key Vault in that region are automatically routed (failed over) to a secondary region with read-only mode.

To prevent Data Loss, Azure SQL Premium/Business Critical is required:
The primary node constantly pushes changes to the secondary nodes in order and ensures that the data is persisted to at least one secondary replica before committing each transaction. 

Active geo-replication
Once geo-replication is set up, you can initiate a geo-failover to a geo-secondary in a different Azure region.
Active geo-replication uses the [Always On availability group](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server) technology to asynchronously replicate the transaction log generated on the primary replica to all geo-replicas.
Up to four geo-secondaries can be created for a primary. 

### Move a SQL database from Windows to Linux with backup and restore techniques.

Create a backup file on Windows with SSMS
Install a bash shell on Windows
Move the backup file to Linux from the bash shell
Restore the backup file on Linux with Transact-SQL
Run a query to verify the migration
You can also create a SQL Server Always On Availability Group to migrate a SQL Server database from Windows to Linux. See [sql-server-linux-availability-group-cross-platform](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-availability-group-cross-platform?view=sql-server-ver16).

Resource Guard: protect backup and recovery configurations by requiring additional authentication before any critical operations.
Recovery Service Vault: provides a centralized management interface for backup and recovery operations
The Microsoft Azure Recovery Services (MARS) agent: can be installed on Windows servers to back up files and folders to Azure. 
Volume Shadow Copy Service (VSS) is a Windows service that provides a snapshot of the server's file system, which is used to create consistent backups.

automatic scaling is supported in Azure Container Apps by setting scaling rules, but not supported in Azure Container Instance (ACI).

After the failover, your storage account type is automatically converted to locally redundant storage (LRS) in the new primary region. You can re-enable geo-redundant storage (GRS) or read-access geo-redundant storage (RA-GRS) for the account." https://learn.microsoft.com/en-us/azure/storage/common/storage-initiate-account-failover?tabs=azure-portal#important- implications-of-unplanned-failover


In Vnet, communication between subnets are enabled by default.

The Azure Application Gateway (service) with Web Application Firewall (WAF) feature provides protection for web applications.

Parent Firewall policy must be in the same region.

Azure CycleCloud is a tool designed to manage and orchestrate third party HPC workloads in Azure.

To configure routing between the Azure virtual networks and the on-premises locations, you should use Border Gateway Protocol (BGP). BGP is a dynamic routing protocol that enables automatic route updates between ExpressRoute circuits and the on-premises sites.

Mapping data flows are visually designed data transformations in Azure Data Factory. Data flows allow data engineers to develop data transformation logic without writing code.

The Integration Runtime to be used to connect to the data store. Integration Runtime supports Azure-SSIS Integration Runtime and Self-hosted Integration Runtime. 
Azure Data Factory supports running SSIS packages in the cloud using Azure-SSIS Integration Runtime. This enables you to continue using your existing SSIS packages while migrating your on-premises databases to Azure SQL Database.
More details:
https://learn.microsoft.com/en-us/azure/data-factory/connector-file-system?tabs=data-factory
https://www.sqlshack.com/copy-data-from-on-premises-data-store-to-an-azure-data-store-using-azure-data-factory/

AKS auto scaling: cluster autoscaler for windows. Virtual Nodes for Linux.
Virtual Nodes allow the AKS cluster to use Azure Container Instances (ACI) as worker nodes, which can be quickly and easily provisioned.
The premium SKU of Azure Container Registry supports several advanced features, including the geo-replication of registries.

premium block blobs: A single blob supports up to 500 requests per second. 

 
Guidelines to optimize performance for your SQL Server on Azure Virtual Machines (VMs) include:
Set host caching to read-only for data file disks.
Set host caching to none for log file disks.
Reference: https://docs.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/performance-guidelines-best-practices-storage

When comparing the cost of an Azure SQL Database Always On Failover Cluster (FCI) to an Azure SQL Database Availability Group (AG), the pricing is generally similar, but FCI can potentially be more expensive due to the requirement for shared storage, which adds an additional cost layer compared to AG that does not need shared storage for replication; meaning, with AG you only pay for the compute resources used by the replicas, while with FCI you also pay for the shared storage infrastructure involved in the cluster.

There are some behavior differences between the functionality of the VNN listener and DNN listener that are important to note:
- Failover time: Failover time is faster when using a DNN listener since there is no need to wait for the network load balancer to detect the failure event and change its routing.
- Existing connections: Connections made to a specific database within a failing-over availability group close, but other connections to the primary replica remain open, since the DNN stays online during the failover process. This is different than a traditional VNN environment where all connections to the primary replica typically close when the availability group fails over, the listener goes offline, and the primary replica transitions to the secondary role. When using a DNN listener, you may need to adjust application connection strings to ensure that connections are redirected to the new primary replica upon failover.
https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/configure-distributed-availability-groups

SQL Server Always On AG，虚拟网络名称（VNN）和分布式网络名称（DNN）的区别：
- VNN 故障转移流程（慢，依赖多）
当主副本发生故障，WSFC集群触发故障转移后：

集群仲裁投票：WSFC集群确认新的主副本。

资源组转移：AG核心资源组（包含网络名称资源和IP地址资源）在新的主节点上联机。

更新负载均衡器：Azure负载均衡器的健康探测检测到新主副本的探测端口（默认59999）有响应，而旧主副本的端口无响应。

LB路由表更新：负载均衡器更新其内部路由表，现在将发送到VIP的流量导向新主副本的节点。

DNS TTL（潜在延迟）：客户端可能缓存了VNN到VIP的DNS记录（遵循TTL），但这通常不是问题，因为VIP本身没有变。

客户端重连：客户端应用程序遇到连接错误后，尝试重连VNN。请求被LB接收，LB将其路由到新的主副本，连接恢复。

关键点：此过程涉及WSFC资源组切换和Azure负载均衡器收敛。负载均衡器的更新通常需要几秒钟（例如，健康探测间隔），这使得整个故障转移对客户端而言的不可用时间通常在10-30秒左右。

- DNN 故障转移流程（快，依赖少）
当主副本发生故障，故障转移完成后：

集群仲裁投票：WSFC集群确认新的主副本。

AG资源转移：AG资源在新的主节点上联机。注意：没有网络名称和IP资源需要转移。

客户端驱动重试：正在运行的客户端应用程序会立即遇到TCP连接错误。

驱动程序介入：客户端驱动程序（如最新的ODBC, JDBC, Microsoft.Data.SqlClient）重新解析DNN DNS，再次获取所有副本的IP列表。

直接连接新主库：驱动程序尝试连接列表中的IP地址。新主副本会接受连接，而其他副本会拒绝。连接迅速恢复。

关键点：此过程完全绕过了Azure负载均衡器和WSFC的虚拟IP资源切换。最耗时的步骤——LB更新——被消除了。客户端驱动的重试和重连非常迅速。因此，DNN的故障转移和连接恢复时间显著更短，通常能控制在10秒以内，甚至更快。


1. Azure Data Factory: Azure Data Factory can be used to create a data pipeline for ETL (Extract, Transform, Load) processes, which can move your data from the on-premises Oracle database to Azure14.
2. Azure Data Lake Storage: Azure Data Lake Storage can act as the intermediary storage area where the transformed data can be placed. Azure Databricks is tightly integrated with Azure Data Lake Storage, making it an ideal choice for storing your data. Please note that while Azure Data Box Gateway and Azure Data Box Edge are used for offline transfer of large amounts of data, and Azure Import/Export service is used for importing large amounts of data into Azure, they might not be necessary if your data can be transferred online or isn't extremely large.

Azure Front Door vs Application Gateway
While both Front Door and Application Gateway are layer 7 (HTTP/HTTPS) load balancers, the primary difference is that Front Door is a non-regional service whereas Application Gateway is a regional service. While Front Door can load balance between your different scale units/clusters units across regions, Application Gateway allows you to load balance between your VMs/containers etc. that is within the scale unit.
Azure Front Door Premium now supports Private Link, which enables private connectivity from a virtual network to a service running in Azure.

(Scaling options for applications in AKS)[https://learn.microsoft.com/en-us/azure/aks/concepts-scale#horizontal-pod-autoscaler]
[manually scaling pods or nodes](https://learn.microsoft.com/en-us/azure/aks/concepts-scale#manually-scale-pods-or-nodes), 
using the [Horizontal pod autoscaler](https://learn.microsoft.com/en-us/azure/aks/concepts-scale#horizontal-pod-autoscaler), 
using the [Cluster autoscaler](https://learn.microsoft.com/en-us/azure/aks/concepts-scale#cluster-autoscaler)
The cluster autoscaler is typically used alongside the horizontal pod autoscaler. When combined, the horizontal pod autoscaler increases or decreases the number of pods based on application demand, and the cluster autoscaler adjusts the number of nodes to run more pods.

Apache Spark: Spark pools in Azure Synapse Analytics provide a distributed data processing framework capable of processing large volumes of data in near-real-time. Spark is highly efficient in handling streaming data and can directly read from Azure Cosmos DB's analytical store with minimal data movement.

a single Azure Monitor Private Link Scope to connect multiple VNets to a Log Analytics workspace. This minimizes administrative overhead.

What is deployment slot
When you deploy your web app, web app on Linux, mobile back end, or API app to [Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/overview), you can use a separate deployment slot instead of the default production slot. This approach is available if you run in the Standard, Premium, or Isolated tier of an App Service plan. Deployment slots are live apps with their own host names. App content and configuration elements can be swapped between two deployment slots, including the production slot.

ACLs are not supported with NFSv3 https://learn.microsoft.com/en-us/azure/storage/blobs/network-file-system-protocol-support