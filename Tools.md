# [MCP Tools Index](#jump-to)

Generated from current specs.

- Total tools: 151
- Hostinger: 94
- n8n: 40
- Docker: 17

## Jump To

- [Hostinger API Tools](#hostinger-api-tools-94)
    - [Billing](#billing)
    - [DNS](#dns)
    - [Domains](#domains)
    - [VPS](#vps)
    - [Firewall](#firewall)
    - [Keys](#keys)
    - [Projects](#projects)
    - [Virtual Machines](#virtual-machines)
    - [Snapshots & Backups](#snapshots--backups)
    - [Post-Install Scripts](#post-install-scripts)
    - [Templates & Datacenters](#templates--datacenters)
    - [Metrics & Actions](#metrics--actions)
    - [PTR / Networking](#ptr--networking)
    - [Monarx](#monarx)
- [n8n API Tools](#n8n-api-tools-40)
    - [Audit](#audit)
    - [Credentials](#credentials)
    - [Executions](#executions)
    - [Workflows](#workflows)
    - [Users](#users)
    - [Tags](#tags)
    - [Source Control](#source-control)
    - [Variables](#variables)
    - [Projects](#projects)
- [Docker MCP Tools](#docker-mcp-tools-17)
    - [CLI Wrappers](#cli-wrappers)
    - [Compose](#compose)
    - [Engine API (Raw)](#engine-api-raw)
    - [Engine Helpers](#engine-helpers)
## Usage

- List: tools/list {}
- Call: tools/call{
                   "name": "<toolName>",
                   "arguments":{"key": "value"}
                  }

## Hostinger API Tools (94) [Back To Top](#jump-to)

### Billing

- billing_getCatalogItemListV1 — Get catalog
item list
- billing_createServiceOrderV1 — Create
service order
- billing_setDefaultPaymentMethodV1 — Set
default payment method
- billing_deletePaymentMethodV1 — Delete
payment method
- billing_getPaymentMethodListV1 — Get
payment method list
- billing_cancelSubscriptionV1 — Cancel
subscription
- billing_getSubscriptionListV1 — Get
subscription list

### DNS

- DNS_getDNSSnapshotV1 — Get DNS snapshot
- DNS_getDNSSnapshotListV1 — Get DNS snapshot
list
- DNS_restoreDNSSnapshotV1 — Restore DNS
snapshot
- DNS_getDNSRecordsV1 — Get DNS records
- DNS_updateDNSRecordsV1 — Update DNS records
- DNS_deleteDNSRecordsV1 — Delete DNS records
- DNS_resetDNSRecordsV1 — Reset DNS records
- DNS_validateDNSRecordsV1 — Validate DNS
records

### Domains

- domains_checkDomainAvailabilityV1 — Check
domain availability
- domains_getDomainForwardingV1 — Get domain
forwarding
- domains_deleteDomainForwardingV1 — Delete
domain forwarding
- domains_createDomainForwardingV1 — Create
domain forwarding
- domains_enableDomainLockV1 — Enable domain
lock
- domains_disableDomainLockV1 — Disable
domain lock
- domains_getDomainDetailsV1 — Get domain
details
- domains_getDomainListV1 — Get domain list
- domains_purchaseNewDomainV1 — Purchase
new domain
- domains_enablePrivacyProtectionV1 — Enable
privacy protection
- domains_disablePrivacyProtectionV1 —
Disable privacy protection
- domains_updateDomainNameserversV1 — Update
domain nameservers
- domains_getWHOISProfileV1 — Get WHOIS
profile
- domains_deleteWHOISProfileV1 — Delete WHOIS
profile
- domains_getWHOISProfileListV1 — Get WHOIS
profile list
- domains_createWHOISProfileV1 — Create WHOIS
profile
- domains_getWHOISProfileUsageV1 — Get WHOIS
profile usage

### VPS

#### Firewall

- VPS_activateFirewallV1 — Activate firewall
- VPS_deactivateFirewallV1 — Deactivate
firewall
- VPS_createNewFirewallV1 — Create new
firewall
- VPS_deleteFirewallV1 — Delete firewall
- VPS_createFirewallRuleV1 — Create firewall
rule
- VPS_updateFirewallRuleV1 — Update firewall
rule
- VPS_deleteFirewallRuleV1 — Delete firewall
rule
- VPS_getFirewallDetailsV1 — Get firewall
details
- VPS_getFirewallListV1 — Get firewall list
- VPS_syncFirewallV1 — Sync firewall

#### Keys

- VPS_attachPublicKeyV1 — Attach public key
- VPS_createPublicKeyV1 — Create public key
- VPS_deletePublicKeyV1 — Delete public key
- VPS_getAttachedPublicKeysV1 — Get attached
public keys
- VPS_getPublicKeysV1 — Get public keys

#### Projects

- VPS_createNewProjectV1 — Create new project
- VPS_deleteProjectV1 — Delete project
- VPS_getProjectListV1 — Get project list
- VPS_getProjectContentsV1 — Get project
contents
- VPS_getProjectContainersV1 — Get project
containers
- VPS_getProjectLogsV1 — Get project logs
- VPS_updateProjectV1 — Update project
- VPS_startProjectV1 — Start project
- VPS_stopProjectV1 — Stop project
- VPS_restartProjectV1 — Restart project

#### Virtual Machines

- VPS_purchaseNewVirtualMachineV1 — Purchase
new virtual machine
- VPS_setupPurchasedVirtualMachineV1 — Setup
purchased virtual machine
- VPS_getVirtualMachinesV1 — Get virtual
machines
- VPS_getVirtualMachineDetailsV1 — Get
virtual machine details
- VPS_startVirtualMachineV1 — Start virtual
machine
- VPS_stopVirtualMachineV1 — Stop virtual
machine
- VPS_restartVirtualMachineV1 — Restart
virtual machine
- VPS_recreateVirtualMachineV1 — Recreate
virtual machine
- VPS_setPanelPasswordV1 — Set panel password
- VPS_setRootPasswordV1 — Set root password
- VPS_setHostnameV1 — Set hostname
- VPS_resetHostnameV1 — Reset hostname
- VPS_setNameserversV1 — Set nameservers
- VPS_startRecoveryModeV1 — Start recovery
mode
- VPS_stopRecoveryModeV1 — Stop recovery mode

#### Snapshots & Backups

- VPS_createSnapshotV1 — Create snapshot
- VPS_deleteSnapshotV1 — Delete snapshot
- VPS_getSnapshotV1 — Get snapshot
- VPS_restoreSnapshotV1 — Restore snapshot
- VPS_getBackupsV1 — Get backups
- VPS_restoreBackupV1 — Restore backup

#### Post-Install Scripts

- VPS_createPostInstallScriptV1 — Create
post-install script
- VPS_getPostInstallScriptsV1 — Get
post-install scripts
- VPS_getPostInstallScriptV1 — Get
post-install script
- VPS_updatePostInstallScriptV1 — Update
post-install script
- VPS_deletePostInstallScriptV1 — Delete
post-install script

#### Templates & Datacenters

- VPS_getTemplatesV1 — Get templates
- VPS_getTemplateDetailsV1 — Get template
details
- VPS_getDataCenterListV1 — Get data center
list

#### Metrics & Actions

- VPS_getMetricsV1 — Get metrics
- VPS_getScanMetricsV1 — Get scan metrics
- VPS_getActionsV1 — Get actions
- VPS_getActionDetailsV1 — Get action details

#### PTR / Networking

- VPS_createPTRRecordV1 — Create PTR record
- VPS_deletePTRRecordV1 — Delete PTR record

#### Monarx

- VPS_installMonarxV1 — Install Monarx
- VPS_uninstallMonarxV1 — Uninstall Monarx

## n8n API Tools (40) [Back To Top](#jump-to)

### Audit

- generateAudit — Generate an audit

### Credentials

- createCredential — Create a credential
- deleteCredential — Delete credential by ID
- getCredentialType — Show credential data
schema
- transferCredential — Transfer a credential
to another project.

### Executions

- getExecutions — Retrieve all executions
- getExecution — Retrieve an execution
- deleteExecution — Delete an execution

### Workflows

- createWorkflow — Create a workflow
- getWorkflows — Retrieve all workflows
- getWorkflow — Retrieves a workflow
- deleteWorkflow — Delete a workflow
- updateWorkflow — Update a workflow
- activateWorkflow — Activate a workflow
- deactivateWorkflow — Deactivate a workflow
- transferWorkflow — Transfer a workflow to
another project.
- getWorkflowTags — Get workflow tags
- updateWorkflowTags — Update tags of a
workflow

### Users

- getUsers — Retrieve all users
- createUser — Create multiple users
- getUser — Get user by ID/Email
- deleteUser — Delete a user
- changeRole — Change a user's global role

### Tags

- createTag — Create a tag
- getTags — Retrieve all tags
- getTag — Retrieves a tag
- deleteTag — Delete a tag
- updateTag — Update a tag

### Source Control

- pull — Pull changes from the remote
repository

### Variables

- createVariable — Create a variable
- getVariables — Retrieve variables
- deleteVariable — Delete a variable

### Projects

- createProject — Create a project
- getProjects — Retrieve projects
- deleteProject — Delete a project
- updateProject — Update a project
- addUsersToProject — Add one or more users
to a project
- deleteUserFromProject — Delete a user from
a project
- changeUserRoleInProject — Change a user's
role in a project

## Docker MCP Tools (17) [Back To Top](#jump-to)

### CLI Wrappers

- docker.ps — List containers
- docker.images — List images
- docker.run — Run a container (gated by
DOCKER_ALLOW_RUN)
- docker.stop — Stop a container
- docker.rm — Remove a container
- docker.logs — Get container logs
- docker.exec — Exec a command in a container
(gated by DOCKER_ALLOW_RUN)

### Compose

- docker.compose.up — docker compose up -d
(gated by DOCKER_ALLOW_RUN)
- docker.compose.down — docker compose down

### Engine API (Raw)

- docker.engine.request — Call Docker Engine
API (unix socket or TCP)

### Engine Helpers
- docker.engine.version — Get Engine version
- docker.engine.images.list — List images via
Engine API
- docker.engine.containers.list — List
containers via Engine API
- docker.engine.containers.inspect — Inspect
a container via Engine API
- docker.engine.containers.stats — Container
stats via Engine API
- docker.engine.containers.logs — Container
logs via Engine API (non-streaming)
- docker.engine.containers.top — Process list
via Engine API