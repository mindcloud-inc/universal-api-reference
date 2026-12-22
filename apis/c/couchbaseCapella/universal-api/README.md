# <img src="https://images.mindcloud.co/apps/icons/couchbase-capella-icon_1776434460122.png" alt="Couchbase Capella logo" width="28" height="28"> Couchbase Capella: Universal API

Use the Couchbase Capella Management API to create and manage organizations, projects, clusters, buckets, App Services, backups, users, API keys, and related Capella resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/couchbaseCapella/latest
- **Category:** IT Operations / Database
- **Actions:** 259
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.couchbase.com/products/capella
- **Vendor API docs:** https://docs.couchbase.com/cloud/management-api-guide/management-api-intro.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/couchbaseCapella/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (259)

### Ai Services Providers

| Action | Operation | Description |
| --- | --- | --- |
| [Create provider](actions/create-provider.md) | create | Creates a provider in Couchbase Capella. |
| [Delete provider](actions/delete-provider.md) | delete | Deletes a provider from Couchbase Capella. |
| [Get provider](actions/get-provider.md) | read | Retrieves a provider from Couchbase Capella. |
| [List providers](actions/list-providers.md) | read | Retrieves providers from Couchbase Capella. |
| [Update provider](actions/update-provider.md) | update | Updates a provider in Couchbase Capella. |

### Ai Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create AI Workflow](actions/create-ai-workflow.md) | create | Creates an AI workflow in Couchbase Capella. |
| [Run an AI Workflow](actions/create-ai-workflow-run.md) | create | Runs an AI workflow in Couchbase Capella. |
| [Delete AI Workflow](actions/delete-ai-workflow.md) | delete | Deletes an AI workflow from Couchbase Capella. |
| [Get AI Workflow](actions/get-ai-workflow.md) | read | Retrieves an AI workflow from Couchbase Capella. |
| [Get AI Workflow Run](actions/get-ai-workflow-run.md) | read | Retrieves an AI workflow run from Couchbase Capella. |
| [Get AI Workflow Run Processed Files](actions/get-ai-workflow-run-processed-files.md) | read | Retrieves an AI workflow run processed files from Couchbase Capella. |
| [List AI Workflow Runs](actions/list-ai-workflow-runs.md) | read | Retrieves AI workflow runs from Couchbase Capella. |
| [List AI Workflows](actions/list-ai-workflows.md) | read | Retrieves AI workflows from Couchbase Capella. |
| [Stop AI Workflow Run](actions/stop-ai-workflow-run.md) | delete | Stops an AI workflow run in Couchbase Capella. |

### Alert Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Alert Integration](actions/delete-alert-integration-by-id.md) | delete | Deletes an alert integration from Couchbase Capella. |
| [Get Alert Integration](actions/get-alert-integration-by-id.md) | read | Retrieves an alert integration from Couchbase Capella. |
| [List Alert Integrations](actions/list-alert-integrations.md) | read | Retrieves alert integrations from Couchbase Capella. |
| [Create Alert Integration](actions/post-alert-integration.md) | create | Creates an alert integration in Couchbase Capella. |
| [Test Alert Integration](actions/post-test-alert-integration.md) | create | Tests an alert integration in Couchbase Capella. |
| [Update Alert Integration](actions/put-alert-integration.md) | update | Updates an alert integration in Couchbase Capella. |

### Allowed Cidrs (app Services)

| Action | Operation | Description |
| --- | --- | --- |
| [Delete App Service Allowed CIDR](actions/delete-app-service-allowed-cidr.md) | delete | Deletes an app service allowed CIDR from Couchbase Capella. |
| [List Allowed CIDRs for an App Service](actions/list-app-service-allowed-cidrs.md) | read | Retrieves allowed CIDRs for an app service from Couchbase Capella. |
| [Create Allowed CIDR](actions/post-app-service-allowed-cidr.md) | create | Creates an allowed CIDR in Couchbase Capella. |

### Allowed Cidrs (cluster)

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Allowed CIDR](actions/delete-allowed-cidr-by-id.md) | delete | Deletes an allowed CIDR from Couchbase Capella. |
| [get allowed CIDR](actions/get-allowed-cidr-by-id.md) | read | Retrieves an allowed CIDR from Couchbase Capella. |
| [List Allowed CIDRs](actions/list-allowed-cidrs.md) | read | Retrieves allowed CIDRs from Couchbase Capella. |
| [Create Allowed CIDR](actions/post-allowed-cidrs.md) | create | Creates an allowed CIDR in Couchbase Capella. |

### Api Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Delete API Key](actions/delete-organization-api-key.md) | delete | Deletes an API key from Couchbase Capella. |
| [Get API Key](actions/get-organization-api-key-by-access-key.md) | read | Retrieves an API key from Couchbase Capella. |
| [List API keys](actions/list-organization-api-keys.md) | read | Retrieves API keys from Couchbase Capella. |
| [Rotate API Key](actions/post-organization-api-key-rotate.md) | create | Rotates an API key in Couchbase Capella. |
| [Create API Key](actions/post-organization-api-keys.md) | create | Creates an API key in Couchbase Capella. |

### App Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create App Endpoint OpenID Connect (OIDC) Provider](actions/create-app-endpoint-oidc-provider.md) | create | Creates an app endpoint OpenID connect (OIDC) provider in Couchbase Capella. |
| [Delete Access Control and Validation function](actions/delete-access-function.md) | delete | Deletes an access control and validation function from Couchbase Capella. |
| [Delete App Endpoint](actions/delete-app-endpoint.md) | delete | Deletes an app endpoint from Couchbase Capella. |
| [Pause or Take an App Endpoint offline](actions/delete-app-endpoint-activation-status.md) | delete | Pauses an or take an app endpoint offline in Couchbase Capella. |
| [Delete App Endpoint OpenID Connect (OIDC) Provider](actions/delete-app-endpoint-oidc-provider.md) | delete | Deletes an app endpoint OpenID connect (OIDC) provider from Couchbase Capella. |
| [Stop Resync](actions/delete-app-endpoint-resync.md) | delete | Stops a resync in Couchbase Capella. |
| [Delete Import Filter](actions/delete-import-filter.md) | delete | Deletes an import filter from Couchbase Capella. |
| [Get Access Control and Validation function](actions/get-access-function.md) | read | Retrieves an access control and validation function from Couchbase Capella. |
| [Get App Endpoint](actions/get-app-endpoint.md) | read | Retrieves an app endpoint from Couchbase Capella. |
| [Get the App Endpoint Cross-Origin Resource Sharing (CORS) Configuration.](actions/get-app-endpoint-cors.md) | read | Retrieves the app endpoint cross-origin resource sharing (CORS) configuration from Couchbase Capella. |
| [Get App Endpoint OpenID Connect (OIDC) Provider](actions/get-app-endpoint-oidc-provider.md) | read | Retrieves an app endpoint OpenID connect (OIDC) provider from Couchbase Capella. |
| [Get Resync Status](actions/get-app-endpoint-resync.md) | read | Retrieves a resync status from Couchbase Capella. |
| [Get Import Filter](actions/get-import-filter.md) | read | Retrieves an import filter from Couchbase Capella. |
| [List App Endpoint Collections](actions/list-app-endpoint-collections.md) | read | Retrieves app endpoint collections from Couchbase Capella. |
| [List App Endpoint OpenID Connect (OIDC) Providers](actions/list-app-endpoint-oidc-providers.md) | read | Retrieves app endpoint OpenID connect (OIDC) providers from Couchbase Capella. |
| [List App Endpoints](actions/list-app-endpoints.md) | read | Retrieves app endpoints from Couchbase Capella. |
| [Create App Endpoint](actions/post-app-endpoint.md) | create | Creates an app endpoint in Couchbase Capella. |
| [Resume or Bring an App Endpoint online](actions/post-app-endpoint-activation-status.md) | create | Resumes an or bring an app endpoint online in Couchbase Capella. |
| [Start Resync](actions/post-app-endpoint-resync.md) | create | Starts a resync in Couchbase Capella. |
| [Upsert custom Access Control and Validation function](actions/put-access-function.md) | update | Upserts a custom access control and validation function in Couchbase Capella. |
| [Update App Endpoint](actions/put-app-endpoint.md) | update | Updates an app endpoint in Couchbase Capella. |
| [Upsert the App Endpoint Cross-Origin Resource Sharing (CORS) Configuration.](actions/put-app-endpoint-cors.md) | update | Upserts an app endpoint cross-origin resource sharing (CORS) configuration in Couchbase Capella. |
| [Upsert Import Filter](actions/put-import-filter.md) | update | Upserts an import filter in Couchbase Capella. |
| [Update App Endpoint Default OIDC Provider](actions/update-app-endpoint-oidc-default-provider.md) | update | Updates an app endpoint default OIDC provider in Couchbase Capella. |
| [Update App Endpoint OpenID Connect (OIDC) Provider](actions/update-app-endpoint-oidc-provider.md) | update | Updates an app endpoint OpenID connect (OIDC) provider in Couchbase Capella. |

### App Services

| Action | Operation | Description |
| --- | --- | --- |
| [Create App Service Admin User](actions/add-app-service-admin-user.md) | create | Creates an app service admin user in Couchbase Capella. |
| [Turn Off App Service](actions/app-service-off.md) | delete | Turns off an app service in Couchbase Capella. |
| [Turn On App Service](actions/app-service-on.md) | create | Turns on an app service in Couchbase Capella. |
| [Delete App Service](actions/delete-app-service.md) | delete | Deletes an app service from Couchbase Capella. |
| [Delete App Service Admin User](actions/delete-app-service-admin-user.md) | delete | Deletes an app service admin user from Couchbase Capella. |
| [Get App Service](actions/get-app-service.md) | read | Retrieves an app service from Couchbase Capella. |
| [Get App Service Admin User](actions/get-app-service-admin-user.md) | read | Retrieves an app service admin user from Couchbase Capella. |
| [Get Public Certificate for App Service](actions/get-app-service-certificate.md) | read | Retrieves a public certificate for app service from Couchbase Capella. |
| [List App Endpoint Admin Users](actions/list-app-endpoint-admin-users.md) | read | Retrieves app endpoint admin users from Couchbase Capella. |
| [List App Service Admin Users](actions/list-app-service-admin-users.md) | read | Retrieves app service admin users from Couchbase Capella. |
| [List AppServices](actions/list-app-services.md) | read | Retrieves AppServices from Couchbase Capella. |
| [Create App Service](actions/post-app-service.md) | create | Creates an app service in Couchbase Capella. |
| [Update App Service](actions/put-app-service.md) | update | Updates an app service in Couchbase Capella. |
| [Update App Service Admin User](actions/update-app-service-admin-user.md) | update | Updates an app service admin user in Couchbase Capella. |

### App Services Audit Logging

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Endpoint Audit Logging Config](actions/get-app-endpoint-audit-log-config.md) | read | Retrieves an app endpoint audit logging config from Couchbase Capella. |
| [List App Endpoint Audit Log Event IDs](actions/get-app-service-audit-log-events.md) | read | Retrieves app endpoint audit log event IDs from Couchbase Capella. |
| [Get Audit Log Export Job](actions/get-app-service-audit-log-export-by-id.md) | read | Retrieves an audit log export job from Couchbase Capella. |
| [Get App Service Audit Log State](actions/get-app-service-audit-log-state.md) | read | Retrieves an app service audit log state from Couchbase Capella. |
| [Get App Service Audit Log Streaming State](actions/get-app-service-audit-log-streaming.md) | read | Retrieves an app service audit log streaming state from Couchbase Capella. |
| [List Audit Log Export Jobs](actions/list-app-service-audit-log-exports.md) | read | Retrieves audit log export jobs from Couchbase Capella. |
| [Start or Resume Audit Log Streaming](actions/patch-app-service-audit-log-streaming.md) | update | Starts an or resume audit log streaming in Couchbase Capella. |
| [Initiate Audit Log Export](actions/post-app-service-audit-log-export.md) | create | Initiates an audit log export in Couchbase Capella. |
| [Update App Endpoint Audit Logging Config](actions/put-app-endpoint-audit-log-config.md) | update | Updates an app endpoint audit logging config in Couchbase Capella. |
| [Enable or Disable App Service Audit Logging](actions/put-app-service-audit-log-state.md) | update | Enables an or disable app service audit logging in Couchbase Capella. |
| [Configure App Service Audit Log Streaming](actions/put-app-service-audit-log-streaming.md) | update | Configures an app service audit log streaming in Couchbase Capella. |

### App Services Log Streaming

| Action | Operation | Description |
| --- | --- | --- |
| [Disable App Service Log Streaming](actions/delete-app-service-log-streaming.md) | delete | Disables an app service log streaming in Couchbase Capella. |
| [Get App Endpoint Log Streaming Config](actions/get-app-endpoint-log-streaming-config.md) | read | Retrieves an app endpoint log streaming config from Couchbase Capella. |
| [Get App Service Log Streaming Configuration and State](actions/get-app-service-log-streaming.md) | read | Retrieves an app service log streaming configuration and state from Couchbase Capella. |
| [Pause App Service Log Streaming](actions/pause-app-service-log-streaming.md) | delete | Pauses an app service log streaming in Couchbase Capella. |
| [Configure App Service Log Streaming](actions/post-app-service-log-streaming.md) | create | Configures an app service log streaming in Couchbase Capella. |
| [Update App Endpoint Log Streaming Config](actions/put-app-endpoint-log-streaming-config.md) | update | Updates an app endpoint log streaming config in Couchbase Capella. |
| [Resume App Service Log Streaming](actions/resume-app-service-log-streaming.md) | create | Resumes an app service log streaming in Couchbase Capella. |

### App Services Private Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Private Endpoint Request](actions/accept-private-endpoint-request.md) | create | Accepts a private endpoint request in Couchbase Capella. |
| [Disable App Service Private Endpoints](actions/delete-app-service-private-endpoints.md) | delete | Disables an app service private endpoints in Couchbase Capella. |
| [Delete Private Endpoint Request](actions/delete-private-endpoint-request.md) | delete | Deletes a private endpoint request from Couchbase Capella. |
| [Get App Service Private Endpoints State](actions/get-app-service-private-endpoints.md) | read | Retrieves an app service private endpoints state from Couchbase Capella. |
| [Get App Service Private Endpoints Command](actions/get-app-service-private-endpoints-command.md) | create | Retrieves an app service private endpoints command from Couchbase Capella. |
| [List App Service Private Endpoints](actions/list-app-service-private-endpoints.md) | read | Retrieves app service private endpoints from Couchbase Capella. |
| [Enable App Service Private Endpoints](actions/post-app-service-private-endpoints.md) | create | Enables an app service private endpoints in Couchbase Capella. |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [List Filterable Audit Log Events](actions/get-audit-log-event-i-ds.md) | read | Retrieves filterable audit log events from Couchbase Capella. |
| [Get Cluster Audit Log Export](actions/get-audit-log-export.md) | read | Retrieves a cluster audit log export from Couchbase Capella. |
| [Get Cluster Audit Log Configuration](actions/get-cluster-audit-settings.md) | read | Retrieves a cluster audit log configuration from Couchbase Capella. |
| [List Cluster Audit Log Export Jobs](actions/list-audit-log-exports.md) | read | Retrieves cluster audit log export jobs from Couchbase Capella. |
| [Create Cluster Audit Log Export job](actions/post-audit-log-export.md) | create | Creates a cluster audit log export job in Couchbase Capella. |
| [Update Cluster Audit Log Configuration](actions/put-cluster-audit-settings.md) | update | Updates a cluster audit log configuration in Couchbase Capella. |

### Backup Schedule (bucket)

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Backup Schedule](actions/delete-backup-schedule.md) | delete | Deletes a backup schedule from Couchbase Capella. |
| [Get Backup Schedule](actions/get-backup-schedule.md) | read | Retrieves a backup schedule from Couchbase Capella. |
| [List Backups](actions/list-backups.md) | read | Retrieves backups from Couchbase Capella. |
| [List Cycles](actions/list-cycles.md) | read | Retrieves cycles from Couchbase Capella. |
| [Create Backup Schedule](actions/post-backup-schedule.md) | create | Creates a backup schedule in Couchbase Capella. |
| [Update Backup Schedule](actions/put-backup-schedule.md) | update | Updates a backup schedule in Couchbase Capella. |

### Backups & Restore (bucket)

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Backup Cycle](actions/delete-backup-cycle-by-id.md) | delete | Deletes a backup cycle from Couchbase Capella. |
| [Get Backup](actions/get-backup-by-id.md) | read | Retrieves a backup from Couchbase Capella. |
| [List Cluster Backups](actions/list-cluster-backups.md) | read | Retrieves cluster backups from Couchbase Capella. |
| [Create Backup](actions/post-backup.md) | create | Creates a backup in Couchbase Capella. |
| [Restore Backup](actions/post-restore.md) | create | Restores a backup in Couchbase Capella. |

### Buckets, Scopes, & Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Bucket](actions/delete-bucket-by-id.md) | delete | Deletes a bucket from Couchbase Capella. |
| [Delete Collection](actions/delete-collection-by-name.md) | delete | Deletes a collection from Couchbase Capella. |
| [Delete Scope](actions/delete-scope-by-name.md) | delete | Deletes a scope from Couchbase Capella. |
| [Flush Bucket Data](actions/flush-bucket.md) | update | Flushes a bucket data in Couchbase Capella. |
| [Get Bucket](actions/get-bucket-by-id.md) | read | Retrieves a bucket from Couchbase Capella. |
| [Get Collection](actions/get-collection-by-name.md) | read | Retrieves a collection from Couchbase Capella. |
| [List Collections](actions/get-collections.md) | read | Retrieves collections from Couchbase Capella. |
| [Get Scope](actions/get-scope-by-name.md) | read | Retrieves a scope from Couchbase Capella. |
| [List Scopes](actions/get-scopes.md) | read | Retrieves scopes from Couchbase Capella. |
| [List Buckets](actions/list-buckets.md) | read | Retrieves buckets from Couchbase Capella. |
| [Create Bucket](actions/post-bucket.md) | create | Creates a bucket in Couchbase Capella. |
| [Create Collection](actions/post-collection.md) | create | Creates a collection in Couchbase Capella. |
| [Create Scope](actions/post-scope.md) | create | Creates a scope in Couchbase Capella. |
| [Update Bucket](actions/put-bucket.md) | update | Updates a bucket in Couchbase Capella. |
| [Update Collection](actions/put-collection.md) | update | Updates a collection in Couchbase Capella. |

### Certificates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Certificate](actions/get-certificate.md) | read | Retrieves a certificate from Couchbase Capella. |

### Cloud Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Cloud Accounts](actions/list-cloud-accounts.md) | read | Retrieves cloud accounts from Couchbase Capella. |

### Cloud Snapshot Backups & Restore

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Cluster Backup](actions/clone.md) | create | Clones a cluster backup in Couchbase Capella. |
| [Create Cloud Snapshot Backup](actions/create-cloud-snapshot-backup.md) | create | Creates a cloud snapshot backup in Couchbase Capella. |
| [Delete Backup](actions/delete-cloud-snapshot-backup.md) | delete | Deletes a backup from Couchbase Capella. |
| [Edit Backup Retention](actions/edit-cloud-snapshot-backup-retention.md) | update | Edits a backup retention in Couchbase Capella. |
| [List Cloud Snapshot Backups](actions/list-cloud-snapshot-backups.md) | read | Retrieves cloud snapshot backups from Couchbase Capella. |
| [List Cloud Snapshot Restores](actions/list-cloud-snapshot-restores.md) | read | Retrieves cloud snapshot restores from Couchbase Capella. |
| [List Available Geographic Regions for Cross-region Operations](actions/list-geographic-regions.md) | read | Retrieves available geographic regions for cross-region operations from Couchbase Capella. |
| [List Cloud Snapshot Backups at the Project Level](actions/list-project-level-cloud-snapshot-backups.md) | read | Retrieves cloud snapshot backups at the project level from Couchbase Capella. |
| [Restore Backup](actions/restore.md) | create | Restores a backup in Couchbase Capella. |

### Cloud Snapshot Backups Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Backup Schedule](actions/delete-cloud-snapshot-backup-schedule.md) | delete | Deletes a backup schedule from Couchbase Capella. |
| [Get Backup Schedule](actions/get-cloud-snapshot-backup-schedule.md) | read | Retrieves a backup schedule from Couchbase Capella. |
| [Upsert Backup Schedule](actions/upsert-cloud-snapshot-backup-schedule.md) | update | Upserts a backup schedule in Couchbase Capella. |

### Clusters

| Action | Operation | Description |
| --- | --- | --- |
| [Turn Off Cluster](actions/cluster-off.md) | delete | Turns off a cluster in Couchbase Capella. |
| [Turn On Cluster](actions/cluster-on.md) | create | Turns on a cluster in Couchbase Capella. |
| [Delete Cluster](actions/delete-cluster.md) | delete | Deletes a cluster from Couchbase Capella. |
| [Get Cluster](actions/get-cluster.md) | read | Retrieves a cluster from Couchbase Capella. |
| [Get Cluster Capacity Statistics](actions/get-cluster-stats.md) | read | Retrieves a cluster capacity statistics from Couchbase Capella. |
| [List Clusters](actions/list-clusters.md) | read | Retrieves clusters from Couchbase Capella. |
| [Create Cluster](actions/post-cluster.md) | create | Creates a cluster in Couchbase Capella. |
| [Migrate Buckets](actions/put-bucket-storage-backend.md) | update | Migrates a buckets in Couchbase Capella. |
| [Update Cluster](actions/put-cluster.md) | update | Updates a cluster in Couchbase Capella. |

### Cmek

| Action | Operation | Description |
| --- | --- | --- |
| [Associate Key with Cluster](actions/associate-cmek.md) | create | Associates a key with cluster in Couchbase Capella. |
| [Delete Azure Key Metadata For Project](actions/delete-azure-key-metadata-for-project.md) | delete | Deletes an Azure key metadata for project from Couchbase Capella. |
| [Delete Key Metadata](actions/delete-key-metadata.md) | delete | Deletes a key metadata from Couchbase Capella. |
| [Enable CMEK For Cloud Services Provider](actions/enable-cmek.md) | update | Enables a CMEK for cloud services provider in Couchbase Capella. |
| [Enable Azure CMEK For Project](actions/enable-cmek-azure-project.md) | update | Enables an Azure CMEK for project in Couchbase Capella. |
| [Get Azure Application ID](actions/get-azure-application-id.md) | read | Retrieves an Azure application ID from Couchbase Capella. |
| [Get Azure Application ID For Project](actions/get-azure-application-id-for-project.md) | read | Retrieves an Azure application ID for a project from Couchbase Capella. |
| [Get Azure Key Metadata For Project](actions/get-azure-key-metadata-for-project.md) | read | Retrieves an Azure key metadata for project from Couchbase Capella. |
| [List Azure Key Metadata For Project](actions/get-azure-key-metadata-list-for-project.md) | read | Retrieves Azure key metadata for project from Couchbase Capella. |
| [Get Key Metadata](actions/get-key-metadata.md) | read | Retrieves a key metadata from Couchbase Capella. |
| [List Key Metadata](actions/get-key-metadata-list.md) | read | Retrieves key metadata from Couchbase Capella. |
| [List Key Rotation History](actions/list-cmek-history.md) | read | Retrieves key rotation history from Couchbase Capella. |
| [Create Azure Key Metadata For Project](actions/post-cmek-azure-metadata-for-project.md) | create | Creates an Azure key metadata for project in Couchbase Capella. |
| [Create Key Metadata](actions/post-cmek-metadata.md) | create | Creates a key metadata in Couchbase Capella. |
| [Rotate Azure Key For Project](actions/rotate-azure-key-metadata-for-project.md) | update | Rotates an Azure key for project in Couchbase Capella. |
| [Rotate Key](actions/rotate-cmek-key.md) | update | Rotates a key in Couchbase Capella. |
| [Unassociate Key from Cluster](actions/unassociate-cmek.md) | create | Unassociates a key from cluster in Couchbase Capella. |

### Data Api

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Data API Private Endpoint Connection](actions/associate-data-api-private-endpoint-request.md) | create | Accepts a data API private endpoint connection in Couchbase Capella. |
| [Disassociate Data API Private Endpoint](actions/disassociate-data-api-private-endpoint.md) | create | Disassociates a data API private endpoint in Couchbase Capella. |
| [Get CLI Commands For Setting Up Private Endpoint Connection](actions/get-data-api-private-endpoint-command.md) | create | Retrieves CLI commands for a private endpoint connection from Couchbase Capella. |
| [Get Data API Status](actions/get-data-api-status.md) | read | Retrieves Data API status from Couchbase Capella. |
| [List Data API Private Endpoints](actions/list-data-api-private-endpoints.md) | read | Retrieves Data API private endpoints from Couchbase Capella. |
| [Update Data API](actions/update-data-api-and-peering.md) | update | Updates a data API in Couchbase Capella. |

### Database Credentials

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Database Credentials](actions/delete-database-credential.md) | delete | Deletes a database credentials from Couchbase Capella. |
| [Get Database Credentials](actions/get-database-credential.md) | read | Retrieves a database credentials from Couchbase Capella. |
| [List Database Credentials](actions/list-database-credentials.md) | read | Retrieves database credentials from Couchbase Capella. |
| [Create Database Credentials](actions/post-database-credential.md) | create | Creates a database credentials in Couchbase Capella. |
| [Update Database Credentials](actions/put-database-credential.md) | update | Updates a database credentials in Couchbase Capella. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event-by-id.md) | read | Retrieves an event from Couchbase Capella. |
| [Get Project Event](actions/get-project-event-by-id.md) | read | Retrieves a project event from Couchbase Capella. |
| [List Events](actions/list-events.md) | read | Retrieves events from Couchbase Capella. |
| [List Events](actions/list-project-events.md) | read | Retrieves events from Couchbase Capella. |

### Free Tier

| Action | Operation | Description |
| --- | --- | --- |
| [Create Free Tier App Service](actions/create-free-tier-app-service.md) | create | Creates a free tier app service in Couchbase Capella. |
| [Create Free Tier Bucket](actions/create-free-tier-bucket.md) | create | Creates a free tier bucket in Couchbase Capella. |
| [Create Free Tier Cluster](actions/create-free-tier-cluster.md) | create | Creates a free tier cluster in Couchbase Capella. |
| [Delete Free Tier App Service](actions/delete-free-tier-app-service.md) | delete | Deletes a free tier app service from Couchbase Capella. |
| [Delete Free Tier Bucket](actions/delete-free-tier-bucket-by-id.md) | delete | Deletes a free tier bucket from Couchbase Capella. |
| [Delete Free Tier Cluster](actions/delete-free-tier-cluster.md) | delete | Deletes a free tier cluster from Couchbase Capella. |
| [Turn Off Free Tier Cluster](actions/free-tier-cluster-off.md) | delete | Turns off a free tier cluster in Couchbase Capella. |
| [Turn On Free Tier Cluster](actions/free-tier-cluster-on.md) | create | Turns on a free tier cluster in Couchbase Capella. |
| [Get Free Tier App Service](actions/get-free-tier-app-service.md) | read | Retrieves a free tier app service from Couchbase Capella. |
| [Get Free Tier Bucket](actions/get-free-tier-bucket-by-id.md) | read | Retrieves a free tier bucket from Couchbase Capella. |
| [Get Free Tier Cluster](actions/get-free-tier-cluster.md) | read | Retrieves a free tier cluster from Couchbase Capella. |
| [List Free Tier Buckets](actions/list-free-tier-buckets.md) | read | Retrieves free tier buckets from Couchbase Capella. |
| [Update Free Tier App Service](actions/update-free-tier-app-service.md) | update | Updates a free tier app service in Couchbase Capella. |
| [Update Free Tier Bucket](actions/update-free-tier-bucket.md) | update | Updates a free tier bucket in Couchbase Capella. |
| [Update Free Tier Cluster](actions/update-free-tier-cluster.md) | update | Updates a free tier cluster in Couchbase Capella. |

### Model Services Api Keys (ai Services)

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-model-api-key.md) | create | Creates an API key in Couchbase Capella. |
| [Delete API key](actions/delete-model-api-key.md) | delete | Deletes an API key from Couchbase Capella. |
| [Get API Key](actions/get-model-api-key.md) | read | Retrieves an API key from Couchbase Capella. |
| [List API keys](actions/list-model-api-keys.md) | read | Retrieves API keys from Couchbase Capella. |

### Models (ai Services)

| Action | Operation | Description |
| --- | --- | --- |
| [Create Model](actions/create-model.md) | create | Creates a model in Couchbase Capella. |
| [Delete Model](actions/destroy-model.md) | delete | Deletes a model from Couchbase Capella. |
| [Get Model Connection String](actions/get-connection-string.md) | read | Retrieves a model connection string from Couchbase Capella. |
| [Get Model](actions/get-model.md) | read | Retrieves a model from Couchbase Capella. |
| [List Models](actions/list-models.md) | read | Retrieves models from Couchbase Capella. |
| [Turn Off Model](actions/model-off.md) | delete | Turns off a model in Couchbase Capella. |
| [Turn On Model](actions/model-on.md) | create | Turns on a model in Couchbase Capella. |
| [Update Model](actions/put-model.md) | update | Updates a model in Couchbase Capella. |

### Network Peers

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Network Peering](actions/delete-network-peering.md) | delete | Deletes a network peering from Couchbase Capella. |
| [Get Azure VNET Peering CLI Command](actions/get-azure-vnet-peering-command.md) | create | Retrieves an Azure VNET peering CLI command from Couchbase Capella. |
| [Get Network Peering record](actions/get-network-peering-record.md) | read | Retrieves a network peering record from Couchbase Capella. |
| [List Network Peering Records](actions/list-network-peering-records.md) | read | Retrieves network peering records from Couchbase Capella. |
| [Create Network Peering](actions/post-network-peering.md) | create | Creates a network peering in Couchbase Capella. |

### On/off Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Cluster On/Off schedule](actions/delete-on-off-schedule.md) | delete | Deletes a cluster on/off schedule from Couchbase Capella. |
| [Get Cluster On/Off schedule](actions/get-on-off-schedule.md) | read | Retrieves a cluster on/off schedule from Couchbase Capella. |
| [Pause Cluster On/Off Schedule](actions/pause-cluster-on-off-schedule.md) | delete | Pauses a cluster on/off schedule in Couchbase Capella. |
| [Create Cluster On/Off schedule](actions/post-on-off-schedule.md) | create | Creates a cluster on/off schedule in Couchbase Capella. |
| [Update Cluster On/Off schedule](actions/put-on-off-schedule.md) | update | Updates a cluster on/off schedule in Couchbase Capella. |
| [Unpause Cluster On/Off Schedule](actions/unpause-cluster-on-off-schedule.md) | create | Unpauses a cluster on/off schedule in Couchbase Capella. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Couchbase Capella. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Couchbase Capella. |
| [Update Organization Configuration](actions/put-organization-configuration.md) | update | Updates an organization configuration in Couchbase Capella. |

### Private Endpoint Service

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Private Endpoint Request](actions/accept-private-endpoint.md) | create | Accepts a private endpoint request in Couchbase Capella. |
| [Reject or disassociate Private Endpoint](actions/delete-private-endpoint.md) | create | Rejects an or disassociate private endpoint in Couchbase Capella. |
| [Disable Private Endpoint Service](actions/disable-private-endpoint-service.md) | delete | Disables a private endpoint service in Couchbase Capella. |
| [Enable Private Endpoint Service](actions/enable-private-endpoint-service.md) | create | Enables a private endpoint service in Couchbase Capella. |
| [Get Private Endpoint CLI Command required to setup private endpoint for specific CSP](actions/get-private-endpoint-command.md) | create | Retrieves a private endpoint CLI command from Couchbase Capella. |
| [Get Private Endpoint Service Status](actions/get-private-endpoint-service-status.md) | read | Retrieves a private endpoint service status from Couchbase Capella. |
| [List Private Endpoints](actions/list-private-endpoints.md) | read | Retrieves private endpoints from Couchbase Capella. |
| [Update Private Endpoint Service Configuration](actions/update-private-endpoint-service.md) | update | Updates a private endpoint service configuration in Couchbase Capella. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project](actions/delete-project-by-id.md) | delete | Deletes a project from Couchbase Capella. |
| [Get Project](actions/get-project-by-id.md) | read | Retrieves a project from Couchbase Capella. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Couchbase Capella. |
| [Create Project](actions/post-project.md) | create | Creates a project in Couchbase Capella. |
| [Update Project](actions/put-project.md) | update | Updates a project in Couchbase Capella. |

### Query Indexes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Index Build Status](actions/index-build-status.md) | read | Retrieves an index build status from Couchbase Capella. |
| [Get Index Properties](actions/index-definition.md) | read | Retrieves an index properties from Couchbase Capella. |
| [Get List Of Index Definitions](actions/list-index-definitions.md) | read | Retrieves a list of index definitions from Couchbase Capella. |
| [Manage Query Indexes](actions/manage-query-indexes.md) | create | Manages a query indexes in Couchbase Capella. |

### Replications

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new replication](actions/create-replication.md) | create | Creates a new replication in Couchbase Capella. |
| [Delete a replication](actions/delete-replication.md) | delete | Deletes a replication from Couchbase Capella. |
| [Get replication details](actions/get-replication.md) | read | Retrieves a replication details from Couchbase Capella. |
| [Get replication job details](actions/get-replication-job.md) | read | Retrieves a replication job details from Couchbase Capella. |
| [List replications for a given cluster](actions/list-cluster-replications.md) | read | Retrieves replications for a given cluster from Couchbase Capella. |
| [List replications for a given project](actions/list-project-replications.md) | read | Retrieves replications for a given project from Couchbase Capella. |
| [Pause a replication](actions/pause-replication.md) | delete | Pauses a replication in Couchbase Capella. |
| [Resume a replication](actions/resume-replication.md) | create | Resumes a replication in Couchbase Capella. |
| [Update an existing replication](actions/update-replication.md) | update | Updates an existing replication in Couchbase Capella. |

### Sample Bucket

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sample Import Bucket](actions/delete-sample-data-by-bucket-id.md) | delete | Deletes a sample import bucket from Couchbase Capella. |
| [Get Sample Import Bucket](actions/get-sample-bucket-by-id.md) | read | Retrieves a sample import bucket from Couchbase Capella. |
| [List Sample Data Import Buckets](actions/list-sample-buckets.md) | read | Retrieves sample data import buckets from Couchbase Capella. |
| [Load Sample Data](actions/post-sample-bucket.md) | create | Loads a sample data in Couchbase Capella. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Couchbase Capella. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Couchbase Capella. |
| [List Users](actions/list-users.md) | read | Retrieves users from Couchbase Capella. |
| [Update User](actions/patch-user.md) | update | Updates a user in Couchbase Capella. |
| [Create User](actions/post-user.md) | create | Creates a user in Couchbase Capella. |

