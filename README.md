# Azure SRE Agent — Scenario Battery

This document presents a collection of **AIOps scenario ideas sourced directly from Azure enterprise customers**, organized by Azure Landing Zone design areas. Each scenario includes a sample prompt to illustrate the expected interaction pattern, but actual prompts may need to be adjusted based on the specific SRE Agent implementation and environment.

The scenarios are classified by execution mode (Scheduled, On-demand, Event-driven, Hybrid) and estimated time savings.

> **Note:** Not all scenarios have been validated or tested against Azure SRE Agent capabilities.

---
## TOP SCENARIOS — QUICK WINS WITH HIGHEST IMPACT

> The following scenarios consistently deliver the most immediate and visible value across Azure enterprise customers. They are listed here as a curated starting point — each scenario also appears in its full Landing Zone category below.

<details>
<summary>Cost anomaly detection</summary>

| | |
|---|---|
| **Description** | Continuously monitors spending patterns to detect unusual spikes or drops that may indicate misconfigurations, runaway resources, or billing errors. |
| **Sample Prompt** | "Analyze the cost data for the last 7 days across all subscriptions. Identify any resource or service where daily cost deviates more than 20% from the 30-day rolling average. Provide the resource ID, cost delta, and likely root cause." |
| **Time Saved** | High |
| **Mode** | Hybrid |
| **Frequency** | Daily + event >20% spike |

</details>

<details>
<summary>Underutilized resources detection</summary>

| | |
|---|---|
| **Description** | Finds resources consuming budget but delivering minimal value based on utilization metrics. |
| **Sample Prompt** | "Scan all VMs, App Services, SQL Databases, and Redis Caches across subscriptions. Flag resources where average CPU < 5%, average connections < 10, or average requests < 100/hour over the last 7 days. Show monthly cost of each underutilized resource." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Orphaned resources & cost impact analysis</summary>

| | |
|---|---|
| **Description** | Finds all types of orphaned resources — unattached disks, unused public IPs, orphaned NICs, empty NSGs, idle Load Balancers, zombie snapshots, unused App Gateways/Front Door backends, and empty App Service Plans — in a single consolidated scan. |
| **Sample Prompt** | "Query all subscriptions for orphaned resources: (1) managed disks not attached to any VM, (2) public IPs not associated with any resource, (3) NICs not attached to a VM, (4) NSGs not associated with any subnet or NIC, (5) Load Balancers with 0 healthy backend instances or 0 bytes processed in 7 days, (6) disk snapshots older than 90 days whose source disk no longer exists, (7) App Gateway/Front Door backend pools with 0 requests in 14 days, (8) App Service Plans hosting 0 apps or only stopped apps. For each, show resource name, type, RG, age, and monthly cost. Summarize total waste." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>RBAC redundancy & over-privilege assessment</summary>

| | |
|---|---|
| **Description** | Analyzes all role assignments across scopes to detect redundancies (e.g., same identity assigned Contributor at both subscription and child resource group level) and over-privileged assignments where a narrower role would suffice. Helps reduce attack surface and simplify access governance. |
| **Sample Prompt** | "Analyze all RBAC role assignments across subscriptions. Identify: (1) redundant assignments — same principal with the same or higher role at a parent scope making child-scope assignments unnecessary, (2) principals with Owner or Contributor that could operate with a narrower built-in role based on their Activity Log operations in the last 30 days, (3) multiple role assignments to the same principal at the same scope that could be consolidated. For each finding, show principal name, type, assigned roles, scopes, and recommended action." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Stale RBAC assignments</summary>

| | |
|---|---|
| **Description** | Finds role assignments granted to principals that no longer exist or haven't signed in, reducing attack surface. |
| **Sample Prompt** | "List all role assignments where: (1) the principal object no longer exists in Entra ID (orphaned SIDs), (2) the user principal hasn't signed in for > 90 days, (3) the service principal has no recent activity. Show assignment scope, role, principal display name/ID, and last sign-in date. Recommend removal." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Service Health incidents & resource impact</summary>

| | |
|---|---|
| **Description** | Detects Azure platform incidents and maps them to specific customer resources to quantify blast radius during outages. |
| **Sample Prompt** | "Check Azure Service Health for any active incidents affecting resources in my subscriptions. Show incident title, affected services, impacted regions, status, and list my specific resources in those regions. For each impacted resource, show current health status and dependent workloads affected. Suggest mitigation actions if available." |
| **Time Saved** | High |
| **Mode** | Event-driven |
| **Frequency** | On new incident |

</details>

<details>
<summary>Planned maintenance awareness</summary>

| | |
|---|---|
| **Description** | Proactively surfaces upcoming Azure maintenance events to plan workload failovers. |
| **Sample Prompt** | "List all planned maintenance events from Azure Service Health for the next 7 days affecting my subscriptions. Show event name, affected service, scheduled window, impacted region, and my resources in that region." |
| **Time Saved** | Low |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Alert fatigue analysis</summary>

| | |
|---|---|
| **Description** | Identifies noisy, low-value alerts that contribute to alert fatigue and reduce team responsiveness. |
| **Sample Prompt** | "Analyze all alert rules that fired in the last 30 days. Identify: (1) alerts that fired > 50 times, (2) alerts that auto-resolved within 5 minutes > 80% of the time, (3) alerts where no action was taken (no comments, no state change). Recommend suppression, threshold adjustment, or consolidation." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Azure Policy assignment assessment</summary>

| | |
|---|---|
| **Description** | Performs a global assessment of all Azure Policy assignments across the management group hierarchy to detect redundancies (same policy assigned at parent and child scope), conflicts (contradictory effects on the same resource type), and shadow assignments (overridden by a higher-scope exemption or a conflicting deny). Provides a clean-sheet view of the effective policy posture. |
| **Sample Prompt** | "List all Azure Policy assignments across the full management group hierarchy. Analyze for: (1) redundant assignments — same policy definition assigned at both a management group and a child subscription/RG, (2) conflicting assignments — policies with contradictory effects (e.g., one enforces 'deny' on a resource type while another applies 'deployIfNotExists' for the same), (3) orphaned assignments referencing deleted or deprecated policy definitions, (4) assignments with parameters that override or negate the intended effect. For each finding, show policy name, assignment scope, effect, and recommended action (remove, consolidate, or fix). Summarize total assignments, redundancies found, and conflicts detected." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

---
## AZURE BILLING AND ACTIVE DIRECTORY TENANT

<details>
<summary>Cost anomaly detection</summary>

| | |
|---|---|
| **Description** | Continuously monitors spending patterns to detect unusual spikes or drops that may indicate misconfigurations, runaway resources, or billing errors. |
| **Sample Prompt** | "Analyze the cost data for the last 7 days across all subscriptions. Identify any resource or service where daily cost deviates more than 20% from the 30-day rolling average. Provide the resource ID, cost delta, and likely root cause." |
| **Time Saved** | High |
| **Mode** | Hybrid |
| **Frequency** | Daily + event >20% spike |

</details>

<details>
<summary>6-month cost summary & trends</summary>

| | |
|---|---|
| **Description** | Provides medium-term cost trend visibility, helping teams understand seasonal patterns and growth trajectory. |
| **Sample Prompt** | "Show me a 6-month cost trend summary for subscription '{subscription_name}'. Break down by month, show total and per-service spend, and identify the top 3 services driving growth." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

<details>
<summary>Top consumer services identification</summary>

| | |
|---|---|
| **Description** | Identifies which Azure services drive the most cost, enabling targeted optimization efforts on highest-impact areas. |
| **Sample Prompt** | "List the top 10 Azure services by cost in the last 30 days across all subscriptions. For each, show current month cost, previous month cost, percentage change, and number of instances." |
| **Time Saved** | Low |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Cost analysis by tag/environment</summary>

| | |
|---|---|
| **Description** | Breaks down Azure spending grouped by environment tags (dev, staging, prod), identifies which environments consume disproportionate budget, and tracks the cost ratio between environments over time. |
| **Sample Prompt** | "Show me the cost breakdown for the last month grouped by the 'Environment' tag across all subscriptions. Show the ratio of each environment's cost to production. Highlight any environment where spend exceeds the previous month by more than 15% or where dev/test exceeds 30% of production cost." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Cross-period cost comparison (MG level)</summary>

| | |
|---|---|
| **Description** | Compares cost across billing periods at Management Group level for executive budget reviews. |
| **Sample Prompt** | "Compare total cost for management group 'Enterprise' between the current month and the same month last year. Break down by subscription, show absolute and percentage change, and highlight any subscription with >25% increase." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

<details>
<summary>Consolidated cost reporting</summary>

| | |
|---|---|
| **Description** | Produces executive-ready cost reports summarizing spend across management groups, subscriptions, and services for leadership reviews. |
| **Sample Prompt** | "Generate a consolidated monthly cost report for all subscriptions under management group 'Production'. Include total spend, month-over-month change, top 10 services by cost, and top 5 fastest-growing resources. Format as a summary suitable for leadership." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

<details>
<summary>Consumption forecast at subscription level</summary>

| | |
|---|---|
| **Description** | Projects future Azure spending based on historical trends to enable budget planning and early warning of overruns. |
| **Sample Prompt** | "Generate a cost consumption forecast for the next 3 months at subscription level. Compare the projected spend against our current budget and alert if forecast exceeds budget by more than 10%." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly + Month-end |

</details>

<details>
<summary>Resources with highest cost increase</summary>

| | |
|---|---|
| **Description** | Identifies individual resources with the sharpest cost growth, catching runaway spending early. |
| **Sample Prompt** | "Identify the top 20 resources with the highest absolute cost increase week-over-week across all subscriptions. For each, show resource name, type, previous week cost, current week cost, delta, and percentage increase." |
| **Time Saved** | High |
| **Mode** | Hybrid |
| **Frequency** | Daily + alert >30% WoW |

</details>

<details>
<summary>Azure Advisor cost recommendations</summary>

| | |
|---|---|
| **Description** | Collects and prioritizes Advisor cost recommendations, showing estimated monthly savings and implementation effort. |
| **Sample Prompt** | "Retrieve all Azure Advisor cost recommendations across all subscriptions. Sort by estimated monthly savings descending. For each, show the resource, recommendation, savings estimate, and whether it can be auto-remediated." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Underutilized resources detection</summary>

| | |
|---|---|
| **Description** | Finds resources consuming budget but delivering minimal value based on utilization metrics. |
| **Sample Prompt** | "Scan all VMs, App Services, SQL Databases, and Redis Caches across subscriptions. Flag resources where average CPU < 5%, average connections < 10, or average requests < 100/hour over the last 7 days. Show monthly cost of each underutilized resource." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>VM SKU right-sizing opportunities</summary>

| | |
|---|---|
| **Description** | Analyzes VM utilization metrics to recommend smaller SKUs that meet workload requirements at lower cost. |
| **Sample Prompt** | "For all running VMs across subscriptions, pull average and P95 CPU and memory utilization for the last 14 days. Identify VMs where P95 CPU < 40% and P95 memory < 60%. Recommend a smaller SKU for each and estimate monthly savings." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Disk tier-down opportunities</summary>

| | |
|---|---|
| **Description** | Identifies managed disks provisioned at a higher tier than their actual IOPS/throughput demands. |
| **Sample Prompt** | "List all Premium SSD and Ultra Disk managed disks. Compare their actual P95 IOPS and throughput over the last 14 days against provisioned tier limits. Recommend tier-down to Standard SSD where actual usage is below Standard SSD limits. Show savings estimate." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Bi-weekly |

</details>

<details>
<summary>Unused Elastic Pools / overprovisioned SQL DTUs</summary>

| | |
|---|---|
| **Description** | Identifies SQL Elastic Pools with low utilization or single databases that have overprovisioned DTU/vCore. |
| **Sample Prompt** | "Find all SQL Elastic Pools with average eDTU utilization < 20% over 14 days, or pools containing only 1 database. Also find standalone SQL databases with average DTU < 10% of provisioned. Recommend right-sized tier and show savings." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Orphaned resources & cost impact analysis</summary>

| | |
|---|---|
| **Description** | Finds all types of orphaned resources — unattached disks, unused public IPs, orphaned NICs, empty NSGs, idle Load Balancers, zombie snapshots, unused App Gateways/Front Door backends, and empty App Service Plans — in a single consolidated scan. |
| **Sample Prompt** | "Query all subscriptions for orphaned resources: (1) managed disks not attached to any VM, (2) public IPs not associated with any resource, (3) NICs not attached to a VM, (4) NSGs not associated with any subnet or NIC, (5) Load Balancers with 0 healthy backend instances or 0 bytes processed in 7 days, (6) disk snapshots older than 90 days whose source disk no longer exists, (7) App Gateway/Front Door backend pools with 0 requests in 14 days, (8) App Service Plans hosting 0 apps or only stopped apps. For each, show resource name, type, RG, age, and monthly cost. Summarize total waste." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Log Analytics workspace ingestion cost analysis</summary>

| | |
|---|---|
| **Description** | Analyzes which data tables and solutions drive the highest log ingestion volume and cost. |
| **Sample Prompt** | "For each Log Analytics workspace, show ingestion volume by table for the last 30 days. Identify top 5 tables by GB ingested. Show daily trend, cost per table, and recommend tables that could be moved to Basic tier or have shorter retention." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Savings Plan / RI opportunities</summary>

| | |
|---|---|
| **Description** | Analyzes steady-state resource usage to identify where Reserved Instances or Savings Plans would reduce costs. |
| **Sample Prompt** | "Analyze compute, database, and App Service usage for the last 30 days. Identify resources with consistent utilization above 70% that would benefit from a 1-year or 3-year Reserved Instance or Savings Plan. Show estimated monthly savings for each." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Bi-weekly |

</details>

<details>
<summary>Reserved Instance expiration tracking</summary>

| | |
|---|---|
| **Description** | Monitors RI expiration dates to prevent coverage gaps and ensure timely renewal decisions. |
| **Sample Prompt** | "List all active Reserved Instances and Savings Plans across all subscriptions. Show name, resource type, expiration date, current utilization percentage, and days until expiry. Alert on any expiring within 90 days." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Budget alerts configuration audit</summary>

| | |
|---|---|
| **Description** | Ensures every subscription and critical resource group has properly configured budget alerts to prevent surprise overruns. |
| **Sample Prompt** | "Check all subscriptions and resource groups tagged 'CostCenter'. Identify those without a budget configured or where budget alerts are set above 100% only. Recommend budget amounts based on 3-month average spend + 20% buffer." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

---

## IDENTITY AND ACCESS MANAGEMENT

<details>
<summary>RBAC redundancy & over-privilege assessment</summary>

| | |
|---|---|
| **Description** | Analyzes all role assignments across scopes to detect redundancies (e.g., same identity assigned Contributor at both subscription and child resource group level) and over-privileged assignments where a narrower role would suffice. Helps reduce attack surface and simplify access governance. |
| **Sample Prompt** | "Analyze all RBAC role assignments across subscriptions. Identify: (1) redundant assignments — same principal with the same or higher role at a parent scope making child-scope assignments unnecessary, (2) principals with Owner or Contributor that could operate with a narrower built-in role based on their Activity Log operations in the last 30 days, (3) multiple role assignments to the same principal at the same scope that could be consolidated. For each finding, show principal name, type, assigned roles, scopes, and recommended action." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>RBAC access audit (who has what)</summary>

| | |
|---|---|
| **Description** | Provides comprehensive visibility into access grants, highlighting over-privileged accounts and stale assignments. |
| **Sample Prompt** | "List all role assignments across subscription '{subscription_name}'. For each, show: principal name, principal type (user/group/SP), role, scope, assignment source (direct/inherited). Flag: (1) Owner/Contributor at subscription scope, (2) assignments to individual users (should be groups), (3) assignments where principal no longer exists in Entra ID." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Permissions required for an action</summary>

| | |
|---|---|
| **Description** | Determines the minimum RBAC permissions required to perform a specific Azure operation, supporting least-privilege design. |
| **Sample Prompt** | "What is the minimum RBAC role or specific permissions needed to perform: '{operation_description}'? Show: (1) required resource provider operations (e.g., Microsoft.Compute/virtualMachines/start/action), (2) matching built-in role(s), (3) if no exact match, a custom role definition JSON with minimum permissions." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | During access request |

</details>

<details>
<summary>Stale RBAC assignments</summary>

| | |
|---|---|
| **Description** | Finds role assignments granted to principals that no longer exist or haven't signed in, reducing attack surface. |
| **Sample Prompt** | "List all role assignments where: (1) the principal object no longer exists in Entra ID (orphaned SIDs), (2) the user principal hasn't signed in for > 90 days, (3) the service principal has no recent activity. Show assignment scope, role, principal display name/ID, and last sign-in date. Recommend removal." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>High-privilege operation tracking</summary>

| | |
|---|---|
| **Description** | Monitors sensitive operations (role assignments, policy changes, key vault access) that could indicate security issues or excessive privilege use. |
| **Sample Prompt** | "Query Activity Log for the last 24 hours. Filter for high-privilege operations: role assignment create/delete, policy assignment create/delete, key vault secret access, subscription-level deployments, management group changes. Show caller, operation, target, and timestamp." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

---

## RESOURCE ORGANIZATION

<details>
<summary>Resources created yesterday</summary>

| | |
|---|---|
| **Description** | Detects new resources provisioned in the last 24 hours, catching shadow IT and unauthorized deployments early. |
| **Sample Prompt** | "List all resources created in the last 24 hours across all subscriptions. Show: resource name, type, resource group, subscription, who created it (from Activity Log), and whether it was created via ARM template/pipeline or manual portal action. Flag resources not matching naming conventions." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Full machine inventory (VM + Arc)</summary>

| | |
|---|---|
| **Description** | Maintains a complete inventory of all compute resources including Azure VMs, Arc-enabled servers, and VMSS instances. |
| **Sample Prompt** | "List all compute resources: Azure VMs, VMSS instances, and Arc-enabled servers across all subscriptions. For each, show: name, OS, SKU/size, power state, region, agent status, patch level (last update date), and monitoring agent (AMA/MMA/none). Summary counts by OS, region, and status." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Resource age tracking</summary>

| | |
|---|---|
| **Description** | Identifies long-running resources that may be forgotten, orphaned, or candidates for modernization. |
| **Sample Prompt** | "Find all resources older than {X} months (default 12) that have had no write operations in their Activity Log in the last 90 days. Show resource name, type, creation date, last activity date, and monthly cost. Flag as potential candidates for decommission review." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Extension health across VMs</summary>

| | |
|---|---|
| **Description** | Monitors VM extension status to catch failed deployments or stuck provisioning that blocks updates and monitoring. |
| **Sample Prompt** | "Check all VM extensions across subscriptions. Identify: (1) extensions in 'Failed' provisioning state, (2) extensions in 'Transitioning' state for > 1 hour, (3) extensions with handler status errors, (4) VMs with conflicting extensions. Show VM name, extension, status, and error message." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Resource group sprawl detection</summary>

| | |
|---|---|
| **Description** | Identifies resource group proliferation that increases management overhead and indicates organizational disorder. |
| **Sample Prompt** | "Analyze all resource groups across subscriptions. Flag: (1) empty RGs with 0 resources, (2) RGs with only 1 resource (consolidation candidate), (3) RGs with names suggesting temporary/test purpose in production, (4) RGs without required tags. Show RG name, resource count, total cost, and creation date." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Resource lock compliance audit</summary>

| | |
|---|---|
| **Description** | Ensures production resources have appropriate delete locks to prevent accidental deletion. |
| **Sample Prompt** | "Check all resources in subscriptions tagged 'Environment=Production'. Identify resources of type VM, SQL Server, Storage Account, Key Vault, and AKS that do NOT have a CanNotDelete or ReadOnly lock. Show resource name, type, RG, and recommend lock type." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Subscription hygiene score</summary>

| | |
|---|---|
| **Description** | Computes a composite health score per subscription measuring operational maturity across multiple dimensions. |
| **Sample Prompt** | "Calculate a hygiene score (0-100) for each subscription based on: (1) tag compliance (20%), (2) resource lock coverage (15%), (3) alert rule coverage (20%), (4) diagnostic settings coverage (15%), (5) policy compliance (15%), (6) Defender for Cloud score (15%). Show score breakdown and improvement recommendations for subscriptions scoring < 70." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Subscription limits approaching</summary>

| | |
|---|---|
| **Description** | Monitors Azure subscription-level limits (resource counts, quotas) to prevent deployment failures from hitting limits. |
| **Sample Prompt** | "Check all subscriptions for resource quota usage. Show: (1) vCPU usage vs limit per family per region, (2) public IP count vs limit, (3) VNet count vs limit, (4) storage account count vs limit. Alert on any quota at > 80% utilization." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Management Group hierarchy audit</summary>

| | |
|---|---|
| **Description** | Validates the MG hierarchy structure, finding misplaced subscriptions or empty management groups. |
| **Sample Prompt** | "Show the full Management Group hierarchy tree. For each MG, show: child subscription count, policies assigned, and RBAC roles. Flag: (1) empty MGs with no children, (2) subscriptions directly under root MG, (3) MGs with conflicting policies compared to parent." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

<details>
<summary>Move resources between subscriptions</summary>

| | |
|---|---|
| **Description** | Validates and plans resource moves between subscriptions, checking for blockers and dependencies. |
| **Sample Prompt** | "Evaluate moving resources from resource group '{source_rg}' to subscription '{target_subscription}'. Run validation: (1) check resource types that support move, (2) identify resources that cannot be moved (locks, dependencies), (3) check quota in target subscription, (4) identify impacted RBAC and policies. Generate the move command with --validate-only first." |
| **Time Saved** | High |
| **Mode** | On-demand |
| **Frequency** | During reorg |

</details>

---

## NETWORK TOPOLOGY AND CONNECTIVITY

<details>
<summary>Private endpoint & public exposure audit</summary>

| | |
|---|---|
| **Description** | Identifies PaaS resources still accessible over public internet that should use Private Endpoints, and inventories all publicly accessible resources for attack surface awareness. |
| **Sample Prompt** | "List all Storage Accounts, SQL Servers, Key Vaults, Cosmos DB, App Services, and other PaaS resources across subscriptions. For each, check: (1) is public network access enabled? (2) are there private endpoints configured? (3) what is the public FQDN/IP? Flag resources with public access enabled but no private endpoint. Show resource, public endpoint, and recommendation." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Public IP inventory & justification</summary>

| | |
|---|---|
| **Description** | Inventories all public IP addresses, identifies orphaned ones, and validates that each attached PIP is justified. |
| **Sample Prompt** | "List all Public IP addresses across subscriptions. For each, show: resource name, IP address, SKU, associated resource (or 'unattached'), allocation method, and creation date. Flag PIPs that are: unattached, attached to stopped VMs, or attached to non-production resources." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Network topology diagram</summary>

| | |
|---|---|
| **Description** | Auto-generates a visual network topology showing VNets, peerings, subnets, gateways, and connected resources. |
| **Sample Prompt** | "Generate a Mermaid diagram showing the network topology for subscription '{subscription_name}'. Include all VNets, their subnets, peering connections, VPN/ExpressRoute gateways, private endpoints, and key resources in each subnet. Show address spaces and peering status." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Network flow evaluation (new rule needed?)</summary>

| | |
|---|---|
| **Description** | Evaluates current effective network security rules to determine if a new rule is needed for a specific traffic flow. |
| **Sample Prompt** | "Evaluate whether traffic from source '{source_ip/subnet}' to destination '{dest_ip/subnet}' on port {port}/{protocol} is currently allowed. Check NSG effective rules, Azure Firewall rules, and route tables in the path. Recommend the specific rule and placement if not allowed." |
| **Time Saved** | High |
| **Mode** | On-demand |
| **Frequency** | During change request |

</details>

<details>
<summary>Azure Firewall rule generation</summary>

| | |
|---|---|
| **Description** | Generates properly structured Azure Firewall rules based on requirements, following naming conventions and best practices. |
| **Sample Prompt** | "Generate an Azure Firewall network rule to allow traffic from subnet '{source_subnet}' to '{destination}' on ports {ports}. Follow naming convention '{prefix}-{direction}-{service}'. Include the az CLI command and Bicep snippet to deploy it." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | During provisioning |

</details>

<details>
<summary>Firewall log analysis (KQL)</summary>

| | |
|---|---|
| **Description** | Analyzes Azure Firewall logs to identify blocked traffic patterns, top talkers, and potential misconfigurations. |
| **Sample Prompt** | "Query Azure Firewall diagnostic logs for the last 24 hours. Show: (1) top 20 denied flows by count, (2) denied flows where source is an internal subnet (potential misconfiguration), (3) allowed flows to suspicious destinations, (4) traffic volume by rule collection." |
| **Time Saved** | High |
| **Mode** | Hybrid |
| **Frequency** | Daily + on-demand |

</details>

<details>
<summary>DNS/VPN troubleshooting</summary>

| | |
|---|---|
| **Description** | Investigates DNS resolution failures and VPN connectivity issues to restore hybrid and name resolution services. |
| **Sample Prompt** | "Diagnose DNS and VPN issues: (1) check DNS resolution failures — which queries are returning NXDOMAIN or SERVFAIL, from which clients, for which domains, (2) check VPN tunnel status — which tunnels are down, disconnect reason, BGP peer state, and last successful connection time. Provide remediation steps." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | During connectivity issues |

</details>

<details>
<summary>Connectivity troubleshooting (VM unreachable)</summary>

| | |
|---|---|
| **Description** | Performs end-to-end connectivity diagnosis when a VM becomes unreachable, checking all network layers. |
| **Sample Prompt** | "VM '{vm_name}' is unreachable. Run connectivity diagnosis: (1) check VM status and boot diagnostics, (2) verify NSG inbound rules for required port, (3) check route table for next hop, (4) verify NIC status, (5) check for IP forwarding issues, (6) verify DNS resolution. Provide step-by-step findings and fix recommendations." |
| **Time Saved** | High |
| **Mode** | Event-driven |
| **Frequency** | On availability alert |

</details>

<details>
<summary>Overly permissive NSG rules audit</summary>

| | |
|---|---|
| **Description** | Identifies network security rules that are too broad, exposing resources to unnecessary risk. |
| **Sample Prompt** | "Scan all NSGs across subscriptions. Flag rules where: (1) source = 'Any' or '0.0.0.0/0' on non-load-balancer ports, (2) destination port = '*' (any), (3) priority allows wide port ranges (>100 ports). Show NSG name, rule name, direction, access, source, destination, and port range. Recommend tighter scoping." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>VNet peering health check</summary>

| | |
|---|---|
| **Description** | Monitors VNet peering connections for status issues, disconnected peerings, or asymmetric configurations. |
| **Sample Prompt** | "List all VNet peerings across subscriptions. Check: (1) peering status (Connected/Disconnected/Initiated), (2) both sides exist and are connected, (3) gateway transit settings are symmetric, (4) address space overlaps. Flag any peering not in 'Connected' state or with misconfigured transit." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>ExpressRoute / VPN Gateway health</summary>

| | |
|---|---|
| **Description** | Monitors hybrid connectivity gateway health, tunnel status, and throughput to prevent outages. |
| **Sample Prompt** | "Check all ExpressRoute circuits and VPN Gateways. Show: (1) circuit/gateway provisioning state, (2) peering state (for ER), (3) tunnel connection status (for VPN), (4) BGP peer state, (5) ingress/egress throughput last 1h vs capacity. Alert on any tunnel down or BGP not established." |
| **Time Saved** | High |
| **Mode** | Hybrid |
| **Frequency** | Every 5 min + alert |

</details>

<details>
<summary>SSL/TLS certificate expiration tracking</summary>

| | |
|---|---|
| **Description** | Tracks certificates across Azure services to prevent outages caused by expired certificates. |
| **Sample Prompt** | "Scan all certificates in: Key Vaults, App Service certificates, Application Gateway SSL certs, Front Door custom domains, and API Management. Show certificate subject, issuer, expiration date, and days remaining. Alert on any certificate expiring within 30 days." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>DDoS protection coverage audit</summary>

| | |
|---|---|
| **Description** | Identifies VNets hosting public-facing workloads without DDoS Protection Standard enabled. |
| **Sample Prompt** | "List all VNets containing subnets with public IP addresses or Application Gateways. Check whether DDoS Protection Standard is enabled on each VNet. Flag VNets with public-facing resources but no DDoS protection. Show VNet name, public resource count, and estimated DDoS plan cost." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

<details>
<summary>Network Watcher flow logs gap analysis</summary>

| | |
|---|---|
| **Description** | Ensures NSG flow logs are enabled for all NSGs to maintain network traffic visibility. |
| **Sample Prompt** | "List all Network Security Groups across subscriptions. Check which have NSG Flow Logs enabled (v2 preferred). Show NSG name, associated subnet/NIC, flow log status, retention days, and traffic analytics status. Flag NSGs without flow logs enabled." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>DNS zone record hygiene</summary>

| | |
|---|---|
| **Description** | Identifies dangling DNS records pointing to deleted Azure resources, which could be hijacked by attackers. |
| **Sample Prompt** | "Query all Azure DNS zones and Private DNS zones. For each A, AAAA, and CNAME record, verify the target resource still exists in the subscription. Flag records where: (1) target IP is not assigned to any resource, (2) CNAME target domain is not resolving, (3) alias records referencing deleted resources." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

---

## SECURITY

<details>
<summary>Defender for Cloud assessment</summary>

| | |
|---|---|
| **Description** | Provides a security posture snapshot from Defender for Cloud, highlighting critical findings and score trends. |
| **Sample Prompt** | "Pull Defender for Cloud assessment for all subscriptions: (1) secure score current and 30-day trend, (2) unhealthy resources by severity (high/medium/low), (3) top 10 recommendations by impacted resource count, (4) new recommendations in last 7 days. Prioritize by exploitability and blast radius." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Certificate renewal automation</summary>

| | |
|---|---|
| **Description** | Monitors certificate expiration in Key Vault and triggers renewal workflows before expiry causes outages. |
| **Sample Prompt** | "Check all certificates in Key Vault accounts across subscriptions. For each: show subject, issuer, expiration date, auto-renewal status, and days remaining. For certificates expiring in < 30 days without auto-renewal: trigger renewal workflow or alert the certificate owner. Show certificates that failed auto-renewal attempts." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Patch compliance reporting</summary>

| | |
|---|---|
| **Description** | Reports on OS patch status across all VMs, identifying machines missing critical security updates. |
| **Sample Prompt** | "Check patch compliance for all VMs and Arc machines: (1) VMs with missing critical/security patches, (2) days since last successful patch assessment, (3) machines with failed update deployments, (4) machines not enrolled in Update Management. Show machine name, OS, missing patch count, last assessment date, and risk level." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

---

## MANAGEMENT

<details>
<summary>Service Health incidents & resource impact</summary>

| | |
|---|---|
| **Description** | Detects Azure platform incidents and maps them to specific customer resources to quantify blast radius during outages. |
| **Sample Prompt** | "Check Azure Service Health for any active incidents affecting resources in my subscriptions. Show incident title, affected services, impacted regions, status, and list my specific resources in those regions. For each impacted resource, show current health status and dependent workloads affected. Suggest mitigation actions if available." |
| **Time Saved** | High |
| **Mode** | Event-driven |
| **Frequency** | On new incident |

</details>

<details>
<summary>Planned maintenance awareness</summary>

| | |
|---|---|
| **Description** | Proactively surfaces upcoming Azure maintenance events to plan workload failovers. |
| **Sample Prompt** | "List all planned maintenance events from Azure Service Health for the next 7 days affecting my subscriptions. Show event name, affected service, scheduled window, impacted region, and my resources in that region." |
| **Time Saved** | Low |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>KQL log queries (common patterns)</summary>

| | |
|---|---|
| **Description** | Generates or executes KQL queries for common operational scenarios to speed up log investigations. |
| **Sample Prompt** | "Run the following investigation on Log Analytics workspace '{workspace}': show all errors (severity >= 3) in the last 2 hours, grouped by source resource, error code, and count. Include sample error messages for the top 5 patterns." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | During troubleshooting |

</details>

<details>
<summary>Log retention policy audit</summary>

| | |
|---|---|
| **Description** | Ensures log retention periods align with compliance requirements and cost optimization goals. |
| **Sample Prompt** | "For each Log Analytics workspace, show the retention period configured per table. Flag: (1) tables with default 30-day retention that contain security or audit data (should be 90+ days), (2) tables with > 365 day retention that are non-compliance (potential cost savings with archive tier)." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

<details>
<summary>Agent health monitoring</summary>

| | |
|---|---|
| **Description** | Monitors the health of monitoring agents (AMA) to ensure telemetry pipeline continuity. |
| **Sample Prompt** | "Check all VMs and Arc machines for monitoring agent health. Identify: (1) machines with no heartbeat in the last 15 minutes, (2) agents in 'Not Ready' or 'Error' state, (3) extension provisioning failures. Show machine name, last heartbeat, agent version, and status." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Diagnostic settings coverage audit</summary>

| | |
|---|---|
| **Description** | Finds resources that lack diagnostic settings, leaving operational blind spots in monitoring. |
| **Sample Prompt** | "Query all resources across subscriptions that support diagnostic settings. Identify those with no diagnostic settings configured, or where settings don't include all available log categories. Group by resource type and show coverage percentage." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Data collection rules audit</summary>

| | |
|---|---|
| **Description** | Validates that Data Collection Rules (DCRs) are correctly configured and associated with target resources. |
| **Sample Prompt** | "List all Data Collection Rules. For each, show: associated resources count, data sources configured, destinations, and transformation status. Flag DCRs with 0 associated resources, DCRs referencing deleted workspaces, or DCRs with no data flowing in the last 24h." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Resource metrics analysis</summary>

| | |
|---|---|
| **Description** | Deep-dives into performance metrics for a specific resource during troubleshooting or capacity planning. |
| **Sample Prompt** | "Pull the key metrics for resource '{resource_id}' over the last 4 hours with 5-minute granularity. Include CPU, memory, disk IOPS, network in/out, and any resource-specific metrics. Highlight any values exceeding 80% of the resource limit." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | During incident |

</details>

<details>
<summary>VM performance anomaly detection</summary>

| | |
|---|---|
| **Description** | Continuously baselines VM performance metrics and alerts when behavior deviates from historical normal. |
| **Sample Prompt** | "For all production VMs, compare current 15-minute CPU, memory, disk queue length, and network metrics against the 7-day baseline for the same time window. Flag any VM where current values exceed 2 standard deviations from baseline." |
| **Time Saved** | High |
| **Mode** | Hybrid |
| **Frequency** | Every 15 min + alert |

</details>

<details>
<summary>Resource health status summary</summary>

| | |
|---|---|
| **Description** | Provides a real-time view of all resource health states to quickly identify degraded infrastructure. |
| **Sample Prompt** | "Query Azure Resource Health for all resources in subscriptions. Show summary: count by health status (Available, Degraded, Unavailable, Unknown). List all resources currently in 'Degraded' or 'Unavailable' state with reason and since-when timestamp." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Every 1h |

</details>

<details>
<summary>SLI/SLO tracking</summary>

| | |
|---|---|
| **Description** | Calculates Service Level Indicators against defined targets to track reliability commitments per workload. |
| **Sample Prompt** | "For workloads tagged 'Tier=Critical', calculate the following SLIs for the last 7 days: (1) Availability = successful requests / total requests, (2) Latency P95 and P99, (3) Error rate. Compare against SLO targets (99.9% availability, P95 < 500ms, error rate < 0.1%). Show burn rate." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Alert rules best-practice audit</summary>

| | |
|---|---|
| **Description** | Evaluates existing alert rules against SRE best practices to find gaps, misconfigurations, or noise generators. |
| **Sample Prompt** | "Audit all alert rules across subscriptions. Identify: (1) rules that fired > 20 times in 7 days (noisy), (2) rules in 'Disabled' state, (3) resources without any alert rule, (4) rules without an action group, (5) rules using static thresholds where dynamic would be better." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

<details>
<summary>Alert fatigue analysis</summary>

| | |
|---|---|
| **Description** | Identifies noisy, low-value alerts that contribute to alert fatigue and reduce team responsiveness. |
| **Sample Prompt** | "Analyze all alert rules that fired in the last 30 days. Identify: (1) alerts that fired > 50 times, (2) alerts that auto-resolved within 5 minutes > 80% of the time, (3) alerts where no action was taken (no comments, no state change). Recommend suppression, threshold adjustment, or consolidation." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Metric alert coverage gap detection</summary>

| | |
|---|---|
| **Description** | Identifies critical resources that have no alert rules, leaving potential outages undetected. |
| **Sample Prompt** | "For all resources tagged 'Tier=Critical' or in resource groups containing 'prod', check if they have at least one alert rule for availability/health. List resources with zero alert rules. Recommend standard alert rules based on resource type best practices." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Fired alerts summary (last 24h)</summary>

| | |
|---|---|
| **Description** | Provides a daily operational summary of all alerts that fired, grouped by severity and resolution status. |
| **Sample Prompt** | "List all alerts that fired in the last 24 hours across all subscriptions. Group by severity (Sev0-Sev4), show count per severity, average time to resolution, and list unresolved alerts with resource name, alert rule, and time fired." |
| **Time Saved** | Low |
| **Mode** | Scheduled |
| **Frequency** | Daily morning |

</details>

<details>
<summary>Operations dashboard generation</summary>

| | |
|---|---|
| **Description** | Auto-generates Azure Monitor dashboards for new workloads with standard SRE metrics panels. |
| **Sample Prompt** | "Generate an Azure Monitor dashboard JSON for resource group '{rg_name}'. Include panels for: VM CPU/memory/disk, App Service requests/errors/response time, SQL DTU/connections, and a service health tile. Use best-practice layout." |
| **Time Saved** | High |
| **Mode** | On-demand |
| **Frequency** | On workload onboarding |

</details>

<details>
<summary>Workbook auto-generation</summary>

| | |
|---|---|
| **Description** | Creates ready-to-use Azure Workbooks tailored to a specific workload's monitoring needs. |
| **Sample Prompt** | "Generate an Azure Workbook for workload in resource group '{rg_name}'. Auto-detect resource types and include relevant panels: (1) resource health overview, (2) key performance metrics per resource type, (3) error/exception trends, (4) cost trend, (5) recent changes. Export as ARM template for deployment." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | On workload onboarding |

</details>

<details>
<summary>Changes in last 24h for a resource</summary>

| | |
|---|---|
| **Description** | Shows all configuration changes to a specific resource during incident investigation, helping correlate changes with symptoms. |
| **Sample Prompt** | "Show all changes detected by Change Analysis and Activity Log for resource '{resource_id}' in the last 24 hours. For each change, show timestamp, property changed, old value, new value, and who initiated it." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | During incident |

</details>

<details>
<summary>Changes by non-service-principal users</summary>

| | |
|---|---|
| **Description** | Identifies manual changes made by human operators that bypassed automation pipelines, a common source of drift and incidents. |
| **Sample Prompt** | "Query the Activity Log for the last 24 hours across all subscriptions. Filter for write/delete operations where the caller is NOT a service principal or managed identity. Group by caller, show operation count, resources affected, and timestamps." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>All write operations across subscription (24h)</summary>

| | |
|---|---|
| **Description** | Provides a daily digest of all infrastructure changes for operational awareness and audit trail. |
| **Sample Prompt** | "Summarize all write and delete operations in subscription '{subscription_name}' in the last 24 hours. Group by resource type, show total operations count, and flag any failed operations. Exclude read-only and diagnostic operations." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Daily digest |

</details>

<details>
<summary>Identify who added a firewall/NSG rule</summary>

| | |
|---|---|
| **Description** | Traces network security rule changes to the specific user and timestamp for security investigation. |
| **Sample Prompt** | "Query the Activity Log for operations on NetworkSecurityGroups and AzureFirewall resources in the last 48 hours. For each rule addition or modification, show: timestamp, caller, resource name, rule name, source/destination configured, and ports." |
| **Time Saved** | High |
| **Mode** | Event-driven |
| **Frequency** | On NSG change alert |

</details>

<details>
<summary>Rollback command generation for bad changes</summary>

| | |
|---|---|
| **Description** | Automatically generates revert commands when a problematic change is identified, reducing MTTR. |
| **Sample Prompt** | "A problematic change was detected on resource '{resource_id}' at {timestamp}. Based on Change Analysis, identify what was modified. Generate the az CLI or ARM API command to revert the change to its previous value. Include a safety check (--what-if where available)." |
| **Time Saved** | High |
| **Mode** | Event-driven |
| **Frequency** | On failed change |

</details>

<details>
<summary>Unauthorized changes outside change window</summary>

| | |
|---|---|
| **Description** | Detects write operations performed outside approved change windows, flagging potential unauthorized modifications. |
| **Sample Prompt** | "Query Activity Log for all write/delete operations that occurred between 22:00 and 06:00 or on weekends in the last 24 hours across production subscriptions. Exclude pre-approved automation service principals. Show caller, operation, resource, and timestamp." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Logic Apps code/definition inspection</summary>

| | |
|---|---|
| **Description** | Examines the Logic App workflow definition to identify structural issues, deprecated connectors, or error-prone patterns. |
| **Sample Prompt** | "Retrieve the workflow definition for Logic App '{logic_app_name}'. Analyze for: (1) actions without error handling (no 'runAfter' failure paths), (2) deprecated connector versions, (3) hardcoded values that should be parameters, (4) loops without concurrency limits, (5) missing retry policies on HTTP actions." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | During debugging |

</details>

<details>
<summary>Support ticket creation (pre-populated)</summary>

| | |
|---|---|
| **Description** | Generates a pre-filled support ticket with all relevant diagnostic context collected by SRE Agent to accelerate resolution. |
| **Sample Prompt** | "Prepare a support ticket for resource '{resource_id}' issue: '{issue_description}'. Collect and include: (1) resource config and SKU, (2) relevant metrics last 4h, (3) related errors in logs, (4) recent changes from Activity Log, (5) Resource Health status. Format as a support request with severity, category, and collected evidence." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | After auto-resolve fails |

</details>

<details>
<summary>MTTR tracking and analysis</summary>

| | |
|---|---|
| **Description** | Tracks Mean Time to Resolve across incidents to identify improvement areas and measure SRE effectiveness. |
| **Sample Prompt** | "Analyze all incidents/alerts from the last 30 days. Calculate: (1) MTTR by severity level, (2) MTTR trend over last 3 months, (3) longest-duration incidents with root cause, (4) incidents that exceeded SLO-based response time. Identify top 3 areas where MTTR could be reduced with automation." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Post-incident review automation</summary>

| | |
|---|---|
| **Description** | Auto-generates a post-incident review document with timeline, changes, metrics, and impact data. |
| **Sample Prompt** | "Incident on resource '{resource_id}' from {start_time} to {end_time} is now resolved. Generate a post-incident review: (1) timeline of events (first alert → detection → response → resolution), (2) changes made during and before incident, (3) metrics during impact window, (4) user/customer impact estimate, (5) action items to prevent recurrence." |
| **Time Saved** | High |
| **Mode** | Event-driven |
| **Frequency** | On incident closure |

</details>

<details>
<summary>RTO/RPO gap analysis</summary>

| | |
|---|---|
| **Description** | Validates that disaster recovery configurations meet stated RTO/RPO targets for each critical workload. |
| **Sample Prompt** | "For all resources tagged 'Tier=Critical', assess DR posture: (1) is backup configured? frequency vs RPO target, (2) is geo-replication enabled? (3) replication lag vs RPO, (4) is there a failover plan? last DR drill date. Flag workloads where configured RPO > stated RPO target or no DR mechanism exists." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

<details>
<summary>Backup policy compliance & gap detection</summary>

| | |
|---|---|
| **Description** | Verifies that all critical resources have backup configured and that backup jobs are completing successfully. |
| **Sample Prompt** | "Audit backup coverage: (1) VMs without Azure Backup enabled, (2) SQL databases without backup (PITR or long-term), (3) Cosmos DB accounts without continuous backup, (4) File shares without backup. Also check: failed backup jobs in last 7 days, backup items not backed up in > 24h. Show resource, backup status, last successful backup, and RPO gap." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>SKU reliability assessment</summary>

| | |
|---|---|
| **Description** | Evaluates resource SKUs against availability requirements, identifying single points of failure or SLA gaps. |
| **Sample Prompt** | "For resources in production tagged 'SLA=99.99%', check: (1) VM — is it using Availability Zones or VMSS? (2) SQL — is it Zone-redundant? (3) Storage — is it GRS/GZRS? (4) App Service — is it Premium or in ASE? Flag any resource where SKU SLA is below the stated target." |
| **Time Saved** | High |
| **Mode** | On-demand |
| **Frequency** | Architecture review |

</details>

---

## GOVERNANCE

<details>
<summary>Custom Policy generation</summary>

| | |
|---|---|
| **Description** | Generates Azure Policy definitions for custom compliance requirements that aren't covered by built-in policies. |
| **Sample Prompt** | "Generate an Azure Policy definition that: {requirement_description}. Include the policy rule, parameters, effect (audit/deny/modify), and the az CLI command to deploy it at subscription scope. Follow Microsoft naming conventions." |
| **Time Saved** | High |
| **Mode** | On-demand |
| **Frequency** | During governance sprint |

</details>

<details>
<summary>Find built-in policy for a requirement</summary>

| | |
|---|---|
| **Description** | Searches Azure's built-in policy catalog to find the best match for a compliance requirement before creating custom. |
| **Sample Prompt** | "I need to enforce that: '{requirement}'. Search Azure built-in policies for matching definitions. Show the top 5 matches with: display name, policy ID, effect type, and description. Indicate which one best fits the requirement and whether parameters need customization." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | During compliance planning |

</details>

<details>
<summary>Policy compliance state monitoring</summary>

| | |
|---|---|
| **Description** | Tracks compliance state trends and identifies resources falling out of compliance over time. |
| **Sample Prompt** | "Show policy compliance summary for subscription '{subscription_name}'. Include: (1) total policies assigned, (2) compliant vs non-compliant resource count, (3) top 10 policies by non-compliance count, (4) resources that became non-compliant in the last 7 days. Show trend vs previous week." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Effective policies per scope</summary>

| | |
|---|---|
| **Description** | Shows all policies that actually apply to a specific scope, helping debug policy conflicts and understand cumulative governance. |
| **Sample Prompt** | "List all effective policies at scope '{scope}' (subscription/RG/resource). Show: policy name, assignment scope (inherited from where), effect, parameters, and exemptions if any. Identify conflicting policies (e.g., one audits and another denies the same condition)." |
| **Time Saved** | Medium |
| **Mode** | On-demand |
| **Frequency** | During audit |

</details>

<details>
<summary>Policy exemptions review</summary>

| | |
|---|---|
| **Description** | Audits policy exemptions to find expired ones and those without proper justification that may be covering non-compliance. |
| **Sample Prompt** | "List all policy exemptions across subscriptions. Show: exemption name, scope, exempted policy, category (waiver/mitigated), expiration date, and description. Flag: (1) exemptions past their expiration date, (2) exemptions without an expiration date, (3) exemptions with no description/justification." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Naming & tagging convention compliance</summary>

| | |
|---|---|
| **Description** | Detects resources that violate organizational naming standards and required tag policies, impacting automation, cost allocation, and operational clarity. |
| **Sample Prompt** | "Check all resources against: (1) naming convention regex per resource type: VMs='{vm_pattern}', RGs='{rg_pattern}', Storage='{storage_pattern}'; (2) required tags: 'Environment', 'CostCenter', 'Owner', 'Application'. Show resources not matching patterns and those missing required tags. Prioritize production resources and sort by monthly cost." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Regulatory compliance dashboard</summary>

| | |
|---|---|
| **Description** | Tracks compliance posture against regulatory frameworks using Defender for Cloud's regulatory compliance assessments. |
| **Sample Prompt** | "Pull Defender for Cloud regulatory compliance assessment for standards: {standards_list e.g., CIS, NIST, PCI-DSS}. Show per-standard: total controls, passing %, failing controls with details, and trend vs last assessment. List the top 10 failing controls by number of impacted resources." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Automated compliance remediation tasks</summary>

| | |
|---|---|
| **Description** | Triggers Azure Policy remediation tasks for resources that are non-compliant with 'DeployIfNotExists' or 'Modify' policies. |
| **Sample Prompt** | "List all non-compliant resources under policies with effect 'DeployIfNotExists' or 'Modify' that have a remediation task available. For each policy: (1) count of remediable resources, (2) create a remediation task if none exists or last task is > 7 days old, (3) check status of in-progress remediation tasks. Report: tasks created, in-progress, and completed." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Weekly |

</details>

<details>
<summary>Azure Policy assignment assessment</summary>

| | |
|---|---|
| **Description** | Performs a global assessment of all Azure Policy assignments across the management group hierarchy to detect redundancies (same policy assigned at parent and child scope), conflicts (contradictory effects on the same resource type), and shadow assignments (overridden by a higher-scope exemption or a conflicting deny). Provides a clean-sheet view of the effective policy posture. |
| **Sample Prompt** | "List all Azure Policy assignments across the full management group hierarchy. Analyze for: (1) redundant assignments — same policy definition assigned at both a management group and a child subscription/RG, (2) conflicting assignments — policies with contradictory effects (e.g., one enforces 'deny' on a resource type while another applies 'deployIfNotExists' for the same), (3) orphaned assignments referencing deleted or deprecated policy definitions, (4) assignments with parameters that override or negate the intended effect. For each finding, show policy name, assignment scope, effect, and recommended action (remove, consolidate, or fix). Summarize total assignments, redundancies found, and conflicts detected." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Monthly |

</details>

---

## PLATFORM AUTOMATION AND DEVOPS

<details>
<summary>Failed deployments in last 24h</summary>

| | |
|---|---|
| **Description** | Surfaces ARM deployment failures with error details to catch broken CI/CD pipelines or misconfigurations early. |
| **Sample Prompt** | "List all ARM deployments in 'Failed' state across all subscriptions in the last 24 hours. For each, show: resource group, deployment name, timestamp, error code, error message, and correlation ID. Group by error code to identify patterns." |
| **Time Saved** | High |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>

<details>
<summary>Export existing resources to ARM/Bicep</summary>

| | |
|---|---|
| **Description** | Exports running infrastructure to IaC templates for adopting infrastructure-as-code on existing environments. |
| **Sample Prompt** | "Export resource group '{rg_name}' to {Bicep/ARM}. Clean up the export: (1) remove read-only and auto-generated properties, (2) parameterize names, SKUs, and locations, (3) add missing dependencies between resources, (4) organize into modules by resource type. Generate the parameter file with current values." |
| **Time Saved** | High |
| **Mode** | On-demand |
| **Frequency** | During IaC adoption |

</details>

<details>
<summary>Tag auto-inheritance from Resource Group</summary>

| | |
|---|---|
| **Description** | Enforces tag consistency by detecting child resources that don't inherit their parent RG's tags and applies them. |
| **Sample Prompt** | "For each resource group with tags 'CostCenter', 'Environment', 'Owner', and 'Application': find child resources missing any of these tags. Generate a remediation script to copy missing tags from parent RG to child resources. Exclude resources where tag value intentionally differs (requires tag 'TagOverride=true')." |
| **Time Saved** | Medium |
| **Mode** | Scheduled |
| **Frequency** | Daily |

</details>
