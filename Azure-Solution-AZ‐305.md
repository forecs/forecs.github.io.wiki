First Attempt 2025/8/4
Passing Score:  700
Score:  551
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