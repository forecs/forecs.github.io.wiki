First Attempt 2025/8/4
Passing Score:  700
Score:  551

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
Azure Cosmos DB offers [multiple database APIs](https://learn.microsoft.com/en-us/azure/cosmos-db/choose-api), which include NoSQL, MongoDB, PostgreSQL, Cassandra, Gremlin, and Table. These APIs allow your applications to treat Azure Cosmos DB as if it were various other databases technologies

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
Managed Identity：System-assigned or User-assigned（独立创建，可以给多个app或用户使用）。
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
SQL Managed instance: CLR is supported, broad compatibility, DB size up to 8TB for 8 vCores, 16TB for other sizes. cross-database queries. does not support serverless tier for automatic scaling.
Azure SQL Database elastic pools: Designed for managing multiple databases with variable and unpredictable usage patterns, but might require significant changes for databases using CLR.
Azure SQL Database single databases: Provides the flexibility to scale compute resources, require significant changes for databases using CLR. 
Azure SQL Database with Hyperscale:  Support multiple read-only replicas, DB size support up to 100TB, not support multi-master writes.
SQL Server 2016 on Azure virtual machines: Increases management overhead, geo-replication not supported.
 Azure Synapse Analytics: is not optimized for online transaction processing (OLTP). Supports up to 128 concurrent queries.
Azure Cosmos DB: supports SQL commands, multi-master writes, and guarantees low latency read operations
(availability options based on service tiers)[https://learn.microsoft.com/en-us/azure/azure-sql/database/high-availability-sla-local-zone-redundancy?view=azuresql&tabs=azure-powershell]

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

Ingest data into Blob Storage  -> Process and transform using Azure Data Factory  -> Load into Synapse Dedicated SQL Pool  -> Refresh OLAP model in Azure Analysis Services or Power BI Premium  -> Expose data to end users efficiently

blob snapshot is for backing up, so blob versioning will be a good choice for roll back to a previous version of File1.txt


## Part 3 Infra
Azure Traffic Manager is a DNS-based traffic load balancer. This service allows you to distribute traffic to your public facing applications across the global Azure regions.
Premium Azure file shares only support LRS and ZRS (Zone-redundant storage), Standard support 4 types (LRS/ZRS/GRS/GZRS).