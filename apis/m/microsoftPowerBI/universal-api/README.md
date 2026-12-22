# <img src="https://images.mindcloud.co/apps/icons/microsoft-power-bi_1774553138737.png" alt="Microsoft Power BI logo" width="28" height="28"> Microsoft Power BI: Universal API

Manage Power BI workspaces, reports, dashboards, datasets, and dataflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftPowerBI/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 289
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft.com/en-us/power-platform/products/power-bi
- **Vendor API docs:** https://learn.microsoft.com/en-us/rest/api/power-bi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (289)

### Admin

| Action | Operation | Description |
| --- | --- | --- |
| [Add Power BI Encryption Key](actions/admin-add-power-bi-encryption-key.md) | create |  |
| [Apps GetAppsAsAdmin](actions/admin-apps-getapps-as-admin.md) | read |  |
| [Apps GetAppUsersAsAdmin](actions/admin-apps-getappusers-as-admin.md) | read |  |
| [Capacities AssignWorkspacesToCapacity](actions/admin-capacities-assignworkspacestocapacity.md) | create |  |
| [Capacities GetCapacityUsersAsAdmin](actions/admin-capacities-getcapacityusers-as-admin.md) | read |  |
| [Capacities UnassignWorkspacesFromCapacity](actions/admin-capacities-unassignworkspacesfromcapacity.md) | create |  |
| [Dashboards GetDashboardsAsAdmin](actions/admin-dashboards-getdashboards-as-admin.md) | read |  |
| [Dashboards GetDashboardsInGroupAsAdmin](actions/admin-dashboards-getdashboards-in-group-as-admin.md) | read |  |
| [Dashboards GetDashboardSubscriptionsAsAdmin](actions/admin-dashboards-getdashboardsubscriptions-as-admin.md) | read |  |
| [Dashboards GetDashboardUsersAsAdmin](actions/admin-dashboards-getdashboardusers-as-admin.md) | read |  |
| [Dashboards GetTilesAsAdmin](actions/admin-dashboards-gettiles-as-admin.md) | read |  |
| [Dataflows ExportDataflowAsAdmin](actions/admin-dataflows-exportdataflow-as-admin.md) | read |  |
| [Dataflows GetDataflowDatasourcesAsAdmin](actions/admin-dataflows-getdataflowdatasources-as-admin.md) | read |  |
| [Dataflows GetDataflowsAsAdmin](actions/admin-dataflows-getdataflows-as-admin.md) | read |  |
| [Dataflows GetDataflowsInGroupAsAdmin](actions/admin-dataflows-getdataflows-in-group-as-admin.md) | read |  |
| [Dataflows GetDataflowUsersAsAdmin](actions/admin-dataflows-getdataflowusers-as-admin.md) | read |  |
| [Dataflows GetUpstreamDataflowsInGroupAsAdmin](actions/admin-dataflows-getupstreamdataflows-in-group-as-admin.md) | read |  |
| [Datasets GetDatasetsAsAdmin](actions/admin-datasets-getdatasets-as-admin.md) | read |  |
| [Datasets GetDatasetsInGroupAsAdmin](actions/admin-datasets-getdatasets-in-group-as-admin.md) | read |  |
| [Datasets GetDatasetToDataflowsLinksInGroupAsAdmin](actions/admin-datasets-getdatasettodataflowslinks-in-group-as-admin.md) | read |  |
| [Datasets GetDatasetUsersAsAdmin](actions/admin-datasets-getdatasetusers-as-admin.md) | read |  |
| [Datasets GetDatasourcesAsAdmin](actions/admin-datasets-getdatasources-as-admin.md) | read |  |
| [Get Activity Events](actions/admin-get-activity-events.md) | read |  |
| [Get Capacities As Admin](actions/admin-get-capacities-as-admin.md) | read |  |
| [Get Power BI Encryption Keys](actions/admin-get-power-bi-encryption-keys.md) | read |  |
| [Get Refreshable For Capacity](actions/admin-get-refreshable-for-capacity.md) | read |  |
| [Get Refreshables](actions/admin-get-refreshables.md) | read |  |
| [Get Refreshables For Capacity](actions/admin-get-refreshables-for-capacity.md) | read |  |
| [Groups AddUserAsAdmin](actions/admin-groups-adduser-as-admin.md) | create |  |
| [Groups DeleteUserAsAdmin](actions/admin-groups-deleteuser-as-admin.md) | delete |  |
| [Groups GetGroupAsAdmin](actions/admin-groups-getgroup-as-admin.md) | read |  |
| [Groups GetGroupsAsAdmin](actions/admin-groups-getgroups-as-admin.md) | read |  |
| [Groups GetGroupUsersAsAdmin](actions/admin-groups-getgroupusers-as-admin.md) | read |  |
| [Groups GetUnusedArtifactsAsAdmin](actions/admin-groups-getunusedartifacts-as-admin.md) | read |  |
| [Groups RestoreDeletedGroupAsAdmin](actions/admin-groups-restoredeletedgroup-as-admin.md) | create |  |
| [Groups UpdateGroupAsAdmin](actions/admin-groups-updategroup-as-admin.md) | update |  |
| [Imports GetImportsAsAdmin](actions/admin-imports-getimports-as-admin.md) | read |  |
| [InformationProtection RemoveLabelsAsAdmin](actions/admin-informationprotection-removelabels-as-admin.md) | create |  |
| [InformationProtection SetLabelsAsAdmin](actions/admin-informationprotection-setlabels-as-admin.md) | create |  |
| [Patch Capacity As Admin](actions/admin-patch-capacity-as-admin.md) | update |  |
| [Pipelines DeleteUserAsAdmin](actions/admin-pipelines-deleteuser-as-admin.md) | delete |  |
| [Pipelines GetPipelinesAsAdmin](actions/admin-pipelines-getpipelines-as-admin.md) | read |  |
| [Pipelines GetPipelineUsersAsAdmin](actions/admin-pipelines-getpipelineusers-as-admin.md) | read |  |
| [Pipelines UpdateUserAsAdmin](actions/admin-pipelines-updateuser-as-admin.md) | create |  |
| [Profiles DeleteProfileAsAdmin](actions/admin-profiles-deleteprofile-as-admin.md) | delete |  |
| [Profiles GetProfilesAsAdmin](actions/admin-profiles-getprofiles-as-admin.md) | read |  |
| [Reports GetReportsAsAdmin](actions/admin-reports-getreports-as-admin.md) | read |  |
| [Reports GetReportsInGroupAsAdmin](actions/admin-reports-getreports-in-group-as-admin.md) | read |  |
| [Reports GetReportSubscriptionsAsAdmin](actions/admin-reports-getreportsubscriptions-as-admin.md) | read |  |
| [Reports GetReportUsersAsAdmin](actions/admin-reports-getreportusers-as-admin.md) | read |  |
| [Rotate Power BI Encryption Key](actions/admin-rotate-power-bi-encryption-key.md) | create |  |
| [Users GetUserArtifactAccessAsAdmin](actions/admin-users-getuserartifactaccess-as-admin.md) | read |  |
| [Users GetUserSubscriptionsAsAdmin](actions/admin-users-getusersubscriptions-as-admin.md) | read |  |
| [WidelySharedArtifacts LinksSharedToWholeOrganization](actions/admin-widelysharedartifacts-linkssharedtowholeorganization.md) | read |  |
| [WidelySharedArtifacts PublishedToWeb](actions/admin-widelysharedartifacts-publishedtoweb.md) | read |  |
| [WorkspaceInfo GetModifiedWorkspaces](actions/admin-workspaceinfo-getmodifiedworkspaces.md) | read |  |
| [WorkspaceInfo GetScanResult](actions/admin-workspaceinfo-getscanresult.md) | read |  |
| [WorkspaceInfo GetScanStatus](actions/admin-workspaceinfo-getscanstatus.md) | read |  |
| [WorkspaceInfo PostWorkspaceInfo](actions/admin-workspaceinfo-postworkspaceinfo.md) | create |  |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Installed App](actions/get-installed-app.md) | read |  |
| [List Installed Apps](actions/list-installed-apps.md) | read |  |

### Apps

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dashboard](actions/apps-get-dashboard.md) | read |  |
| [Get Tile](actions/apps-get-tile.md) | read |  |
| [Get Tiles](actions/apps-get-tiles.md) | read |  |

### Available Features

| Action | Operation | Description |
| --- | --- | --- |
| [Get Available Feature By Name](actions/available-features-get-available-feature-by-name.md) | read |  |
| [Get Available Features](actions/available-features-get-available-features.md) | read |  |

### Capacities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Capacities](actions/capacities-get-capacities.md) | read |  |
| [Get Refreshable For Capacity](actions/capacities-get-refreshable-for-capacity.md) | read |  |
| [Get Refreshables](actions/capacities-get-refreshables.md) | read |  |
| [Get Refreshables For Capacity](actions/capacities-get-refreshables-for-capacity.md) | read |  |
| [Get Workload](actions/capacities-get-workload.md) | read |  |
| [Get Workloads](actions/capacities-get-workloads.md) | read |  |
| [Groups AssignMyWorkspaceToCapacity](actions/capacities-groups-assignmyworkspacetocapacity.md) | create |  |
| [Groups AssignToCapacity](actions/capacities-groups-assigntocapacity.md) | create |  |
| [Groups CapacityAssignmentStatus](actions/capacities-groups-capacityassignmentstatus.md) | read |  |
| [Groups CapacityAssignmentStatusMyWorkspace](actions/capacities-groups-capacityassignmentstatusmyworkspace.md) | read |  |
| [Patch Workload](actions/capacities-patch-workload.md) | update |  |

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Add Dashboard in Workspace](actions/add-dashboard-in-workspace.md) | create |  |
| [Delete Dashboard in Workspace](actions/delete-dashboard-in-workspace.md) | delete |  |
| [Get Dashboard in Workspace](actions/get-dashboard-in-workspace.md) | read |  |
| [List Dashboards in Installed App](actions/list-dashboards-in-installed-app.md) | read |  |
| [List Dashboards in Workspace](actions/list-dashboards-in-workspace.md) | read |  |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [Add Dashboard](actions/dashboards-add-dashboard.md) | create |  |
| [Clone Tile](actions/dashboards-clone-tile.md) | create |  |
| [Clone Tile In Group](actions/dashboards-clone-tile-in-group.md) | create |  |
| [Delete Dashboard](actions/dashboards-delete-dashboard.md) | delete |  |
| [Get Dashboard](actions/dashboards-get-dashboard.md) | read |  |
| [Get Dashboards](actions/dashboards-get-dashboards.md) | read |  |
| [Get Tile](actions/dashboards-get-tile.md) | read |  |
| [Get Tiles](actions/dashboards-get-tiles.md) | read |  |

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Dataset Datasources](actions/list-dataset-datasources.md) | read |  |

### Dataflow

| Action | Operation | Description |
| --- | --- | --- |
| [List Dataflows in Workspace](actions/list-dataflows-in-workspace.md) | read |  |

### Dataflow Storage Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataflow Storage Accounts](actions/dataflow-storage-accounts-get-dataflow-storage-accounts.md) | read |  |
| [Groups AssignToDataflowStorage](actions/dataflow-storage-accounts-groups-assigntodataflowstorage.md) | create |  |

### Dataflows

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Dataflow Transaction](actions/dataflows-cancel-dataflow-transaction.md) | create |  |
| [Delete Dataflow](actions/dataflows-delete-dataflow.md) | delete |  |
| [Get Dataflow](actions/dataflows-get-dataflow.md) | read |  |
| [Get Dataflow Data Sources](actions/dataflows-get-dataflow-data-sources.md) | read |  |
| [Get Dataflow Transactions](actions/dataflows-get-dataflow-transactions.md) | read |  |
| [Get Upstream Dataflows In Group](actions/dataflows-get-upstream-dataflows-in-group.md) | read |  |
| [Refresh Dataflow](actions/dataflows-refresh-dataflow.md) | create |  |
| [Save Dataflow Gen One As Dataflow Gen Two](actions/dataflows-save-dataflow-gen-one-as-dataflow-gen-two.md) | create |  |
| [Update Dataflow](actions/dataflows-update-dataflow.md) | update |  |
| [Update Refresh Schedule](actions/dataflows-update-refresh-schedule.md) | update |  |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Dataset in Workspace](actions/delete-dataset-in-workspace.md) | delete |  |
| [Get Dataset in Workspace](actions/get-dataset-in-workspace.md) | read |  |
| [List Datasets in Workspace](actions/list-datasets-in-workspace.md) | read |  |

### Dataset Refresh

| Action | Operation | Description |
| --- | --- | --- |
| [List Dataset Refresh History in Workspace](actions/list-dataset-refresh-history-in-workspace.md) | read |  |
| [Refresh Dataset in Workspace](actions/refresh-dataset-in-workspace.md) | create |  |

### Dataset Table Row

| Action | Operation | Description |
| --- | --- | --- |
| [Add Rows to Push Dataset Table in Workspace](actions/add-rows-to-push-dataset-table-in-workspace.md) | create |  |
| [Delete Rows from Push Dataset Table in Workspace](actions/delete-rows-from-push-dataset-table-in-workspace.md) | delete |  |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Bind To Gateway](actions/datasets-bind-to-gateway.md) | create |  |
| [Bind To Gateway In Group](actions/datasets-bind-to-gateway-in-group.md) | create |  |
| [Cancel Refresh](actions/datasets-cancel-refresh.md) | delete |  |
| [Cancel Refresh In Group](actions/datasets-cancel-refresh-in-group.md) | delete |  |
| [Delete Dataset](actions/datasets-delete-dataset.md) | delete |  |
| [Discover Gateways](actions/datasets-discover-gateways.md) | read |  |
| [Discover Gateways In Group](actions/datasets-discover-gateways-in-group.md) | read |  |
| [Execute Dax Queries](actions/datasets-execute-dax-queries.md) | create |  |
| [Execute Dax Queries In Group](actions/datasets-execute-dax-queries-in-group.md) | create |  |
| [Execute Queries](actions/datasets-execute-queries.md) | create |  |
| [Execute Queries In Group](actions/datasets-execute-queries-in-group.md) | create |  |
| [Get Dataset](actions/datasets-get-dataset.md) | read |  |
| [Get Dataset To Dataflows Links In Group](actions/datasets-get-dataset-to-dataflows-links-in-group.md) | read |  |
| [Get Dataset Users](actions/datasets-get-dataset-users.md) | read |  |
| [Get Dataset Users In Group](actions/datasets-get-dataset-users-in-group.md) | read |  |
| [Get Datasets](actions/datasets-get-datasets.md) | read |  |
| [Get Datasources](actions/datasets-get-datasources.md) | read |  |
| [Get Direct Query Refresh Schedule](actions/datasets-get-direct-query-refresh-schedule.md) | read |  |
| [Get Direct Query Refresh Schedule In Group](actions/datasets-get-direct-query-refresh-schedule-in-group.md) | read |  |
| [Get Gateway Datasources](actions/datasets-get-gateway-datasources.md) | read |  |
| [Get Gateway Datasources In Group](actions/datasets-get-gateway-datasources-in-group.md) | read |  |
| [Get Parameters](actions/datasets-get-parameters.md) | read |  |
| [Get Parameters In Group](actions/datasets-get-parameters-in-group.md) | read |  |
| [Get Query Scale Out Sync Status](actions/datasets-get-query-scale-out-sync-status.md) | read |  |
| [Get Query Scale Out Sync Status In Group](actions/datasets-get-query-scale-out-sync-status-in-group.md) | read |  |
| [Get Refresh Execution Details](actions/datasets-get-refresh-execution-details.md) | read |  |
| [Get Refresh Execution Details In Group](actions/datasets-get-refresh-execution-details-in-group.md) | read |  |
| [Get Refresh History](actions/datasets-get-refresh-history.md) | read |  |
| [Get Refresh Schedule](actions/datasets-get-refresh-schedule.md) | read |  |
| [Get Refresh Schedule In Group](actions/datasets-get-refresh-schedule-in-group.md) | read |  |
| [Post Dataset User](actions/datasets-post-dataset-user.md) | create |  |
| [Post Dataset User In Group](actions/datasets-post-dataset-user-in-group.md) | create |  |
| [Put Dataset User](actions/datasets-put-dataset-user.md) | update |  |
| [Put Dataset User In Group](actions/datasets-put-dataset-user-in-group.md) | update |  |
| [Refresh Dataset](actions/datasets-refresh-dataset.md) | create |  |
| [Set All Dataset Connections](actions/datasets-set-all-dataset-connections.md) | create |  |
| [Set All Dataset Connections In Group](actions/datasets-set-all-dataset-connections-in-group.md) | create |  |
| [Take Over In Group](actions/datasets-take-over-in-group.md) | create |  |
| [Trigger Query Scale Out Sync](actions/datasets-trigger-query-scale-out-sync.md) | create |  |
| [Trigger Query Scale Out Sync In Group](actions/datasets-trigger-query-scale-out-sync-in-group.md) | create |  |
| [Update Dataset](actions/datasets-update-dataset.md) | update |  |
| [Update Dataset In Group](actions/datasets-update-dataset-in-group.md) | update |  |
| [Update Datasources](actions/datasets-update-datasources.md) | create |  |
| [Update Datasources In Group](actions/datasets-update-datasources-in-group.md) | create |  |
| [Update Direct Query Refresh Schedule](actions/datasets-update-direct-query-refresh-schedule.md) | update |  |
| [Update Direct Query Refresh Schedule In Group](actions/datasets-update-direct-query-refresh-schedule-in-group.md) | update |  |
| [Update Parameters](actions/datasets-update-parameters.md) | create |  |
| [Update Parameters In Group](actions/datasets-update-parameters-in-group.md) | create |  |
| [Update Refresh Schedule](actions/datasets-update-refresh-schedule.md) | update |  |
| [Update Refresh Schedule In Group](actions/datasets-update-refresh-schedule-in-group.md) | update |  |

### Embed Token

| Action | Operation | Description |
| --- | --- | --- |
| [Dashboards GenerateTokenInGroup](actions/embed-token-dashboards-generatetoken-in-group.md) | create |  |
| [Datasets GenerateTokenInGroup](actions/embed-token-datasets-generatetoken-in-group.md) | create |  |
| [Generate Token](actions/embed-token-generate-token.md) | create |  |
| [Reports GenerateTokenInGroup](actions/embed-token-reports-generatetoken-in-group.md) | create |  |
| [Reports GenerateTokenForCreateInGroup](actions/embed-token-reports-generatetokenforcreate-in-group.md) | create |  |
| [Tiles GenerateTokenInGroup](actions/embed-token-tiles-generatetoken-in-group.md) | create |  |

### Gateways

| Action | Operation | Description |
| --- | --- | --- |
| [Add Datasource User](actions/gateways-add-datasource-user.md) | create |  |
| [Create Datasource](actions/gateways-create-datasource.md) | create |  |
| [Delete Datasource](actions/gateways-delete-datasource.md) | delete |  |
| [Delete Datasource User](actions/gateways-delete-datasource-user.md) | delete |  |
| [Get Datasource](actions/gateways-get-datasource.md) | read |  |
| [Get Datasource Status](actions/gateways-get-datasource-status.md) | read |  |
| [Get Datasource Users](actions/gateways-get-datasource-users.md) | read |  |
| [Get Datasources](actions/gateways-get-datasources.md) | read |  |
| [Get Gateway](actions/gateways-get-gateway.md) | read |  |
| [Get Gateways](actions/gateways-get-gateways.md) | read |  |
| [Update Datasource](actions/gateways-update-datasource.md) | update |  |

### Goalnotes Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Delete By ID](actions/goal-notes-preview-delete-by-id.md) | delete |  |
| [Patch By ID](actions/goal-notes-preview-patch-by-id.md) | update |  |
| [Post](actions/goal-notes-preview-post.md) | create |  |

### Goals Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Delete By ID](actions/goals-preview-delete-by-id.md) | delete |  |
| [Delete Goal Current Value Connection](actions/goals-preview-delete-goal-current-value-connection.md) | create |  |
| [Delete Goal Target Value Connection](actions/goals-preview-delete-goal-target-value-connection.md) | create |  |
| [Get](actions/goals-preview-get.md) | read |  |
| [Get By ID](actions/goals-preview-get-by-id.md) | read |  |
| [Get Refresh History](actions/goals-preview-get-refresh-history.md) | read |  |
| [Patch By ID](actions/goals-preview-patch-by-id.md) | update |  |
| [Post](actions/goals-preview-post.md) | create |  |
| [Refresh Goal Current Value](actions/goals-preview-refresh-goal-current-value.md) | create |  |
| [Refresh Goal Target Value](actions/goals-preview-refresh-goal-target-value.md) | create |  |

### Goalsstatusrules Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Delete](actions/goals-status-rules-preview-delete.md) | delete |  |
| [Get](actions/goals-status-rules-preview-get.md) | read |  |
| [Post](actions/goals-status-rules-preview-post.md) | create |  |

### Goalvalues Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Delete By ID](actions/goal-values-preview-delete-by-id.md) | delete |  |
| [Get](actions/goal-values-preview-get.md) | read |  |
| [Get By ID](actions/goal-values-preview-get-by-id.md) | read |  |
| [Patch By ID](actions/goal-values-preview-patch-by-id.md) | update |  |
| [Post](actions/goal-values-preview-post.md) | create |  |

### Import

| Action | Operation | Description |
| --- | --- | --- |
| [Get Import in Workspace](actions/get-import-in-workspace.md) | read |  |
| [Import Excel Workbook in Workspace](actions/import-excel-workbook-in-workspace.md) | create |  |
| [List Imports in Workspace](actions/list-imports-in-workspace.md) | read |  |

### Imports

| Action | Operation | Description |
| --- | --- | --- |
| [Create Temporary Upload Location](actions/imports-create-temporary-upload-location.md) | create |  |
| [Create Temporary Upload Location In Group](actions/imports-create-temporary-upload-location-in-group.md) | create |  |
| [Get Import](actions/imports-get-import.md) | read |  |
| [Get Imports](actions/imports-get-imports.md) | read |  |
| [Post Import](actions/imports-post-import.md) | create |  |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report Page](actions/get-report-page.md) | read |  |
| [List Report Pages](actions/list-report-pages.md) | read |  |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Workspace](actions/pipelines-assign-workspace.md) | create |  |
| [Create Pipeline](actions/pipelines-create-pipeline.md) | create |  |
| [Delete Pipeline](actions/pipelines-delete-pipeline.md) | delete |  |
| [Delete Pipeline User](actions/pipelines-delete-pipeline-user.md) | delete |  |
| [Deploy All](actions/pipelines-deploy-all.md) | create |  |
| [Get Pipeline](actions/pipelines-get-pipeline.md) | read |  |
| [Get Pipeline Operation](actions/pipelines-get-pipeline-operation.md) | read |  |
| [Get Pipeline Operations](actions/pipelines-get-pipeline-operations.md) | read |  |
| [Get Pipeline Stage Artifacts](actions/pipelines-get-pipeline-stage-artifacts.md) | read |  |
| [Get Pipeline Stages](actions/pipelines-get-pipeline-stages.md) | read |  |
| [Get Pipeline Users](actions/pipelines-get-pipeline-users.md) | read |  |
| [Get Pipelines](actions/pipelines-get-pipelines.md) | read |  |
| [Selective Deploy](actions/pipelines-selective-deploy.md) | create |  |
| [Unassign Workspace](actions/pipelines-unassign-workspace.md) | create |  |
| [Update Pipeline](actions/pipelines-update-pipeline.md) | update |  |
| [Update Pipeline User](actions/pipelines-update-pipeline-user.md) | create |  |

### Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Create Profile](actions/profiles-create-profile.md) | create |  |
| [Delete Profile](actions/profiles-delete-profile.md) | delete |  |
| [Get Profile](actions/profiles-get-profile.md) | read |  |
| [Get Profiles](actions/profiles-get-profiles.md) | read |  |
| [Update Profile](actions/profiles-update-profile.md) | update |  |

### Push Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Push Dataset in Workspace](actions/create-push-dataset-in-workspace.md) | create |  |

### Push Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Datasets DeleteRows](actions/push-datasets-datasets-deleterows.md) | delete |  |
| [Datasets GetTables](actions/push-datasets-datasets-gettables.md) | read |  |
| [Datasets GetTablesInGroup](actions/push-datasets-datasets-gettables-in-group.md) | read |  |
| [Datasets PostDataset](actions/push-datasets-datasets-postdataset.md) | create |  |
| [Datasets PostRows](actions/push-datasets-datasets-postrows.md) | create |  |
| [Datasets PutTable](actions/push-datasets-datasets-puttable.md) | update |  |
| [Datasets PutTableInGroup](actions/push-datasets-datasets-puttable-in-group.md) | update |  |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Report in Workspace](actions/clone-report-in-workspace.md) | create |  |
| [Delete Report in Workspace](actions/delete-report-in-workspace.md) | delete |  |
| [Get Report in Installed App](actions/get-report-in-installed-app.md) | read |  |
| [Get Report in Workspace](actions/get-report-in-workspace.md) | read |  |
| [List Reports in Installed App](actions/list-reports-in-installed-app.md) | read |  |
| [List Reports in Workspace](actions/list-reports-in-workspace.md) | read |  |
| [Rebind Report in Workspace](actions/rebind-report-in-workspace.md) | update |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Bind To Gateway](actions/reports-bind-to-gateway.md) | create |  |
| [Bind To Gateway In Group](actions/reports-bind-to-gateway-in-group.md) | create |  |
| [Clone Report](actions/reports-clone-report.md) | create |  |
| [Delete Report](actions/reports-delete-report.md) | delete |  |
| [Export Report](actions/reports-export-report.md) | read |  |
| [Export Report In Group](actions/reports-export-report-in-group.md) | read |  |
| [Export To File](actions/reports-export-to-file.md) | create |  |
| [Export To File In Group](actions/reports-export-to-file-in-group.md) | create |  |
| [Get Datasources](actions/reports-get-datasources.md) | read |  |
| [Get Datasources In Group](actions/reports-get-datasources-in-group.md) | read |  |
| [Get Export To File Status](actions/reports-get-export-to-file-status.md) | read |  |
| [Get Export To File Status In Group](actions/reports-get-export-to-file-status-in-group.md) | read |  |
| [Get File Of Export To File](actions/reports-get-file-of-export-to-file.md) | read |  |
| [Get File Of Export To File In Group](actions/reports-get-file-of-export-to-file-in-group.md) | read |  |
| [Get Page](actions/reports-get-page.md) | read |  |
| [Get Pages](actions/reports-get-pages.md) | read |  |
| [Get Report](actions/reports-get-report.md) | read |  |
| [Get Reports](actions/reports-get-reports.md) | read |  |
| [Rebind Report](actions/reports-rebind-report.md) | create |  |
| [Take Over In Group](actions/reports-take-over-in-group.md) | create |  |
| [Update Datasources](actions/reports-update-datasources.md) | create |  |
| [Update Datasources In Group](actions/reports-update-datasources-in-group.md) | create |  |
| [Update Report Content](actions/reports-update-report-content.md) | create |  |
| [Update Report Content In Group](actions/reports-update-report-content-in-group.md) | create |  |

### Scorecards Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Delete By ID](actions/scorecards-preview-delete-by-id.md) | delete |  |
| [Get](actions/scorecards-preview-get.md) | read |  |
| [Get By ID](actions/scorecards-preview-get-by-id.md) | read |  |
| [Get Scorecard By Report Id](actions/scorecards-preview-get-scorecard-by-report-id.md) | read |  |
| [Move Goals](actions/scorecards-preview-move-goals.md) | create |  |
| [Patch By ID](actions/scorecards-preview-patch-by-id.md) | update |  |
| [Post](actions/scorecards-preview-post.md) | create |  |

### Template Apps

| Action | Operation | Description |
| --- | --- | --- |
| [Create Install Ticket](actions/template-apps-create-install-ticket.md) | create |  |

### Tile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dashboard Tile](actions/get-dashboard-tile.md) | read |  |
| [List Dashboard Tiles](actions/list-dashboard-tiles.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Users](actions/list-workspace-users.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Refresh User Permissions](actions/users-refresh-user-permissions.md) | create |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create |  |
| [Delete Workspace](actions/delete-workspace.md) | delete |  |
| [Get Workspace](actions/get-workspace.md) | read |  |
| [List Workspaces](actions/list-workspaces.md) | read |  |
| [Update Workspace](actions/update-workspace.md) | update |  |

### Workspace User

| Action | Operation | Description |
| --- | --- | --- |
| [Add Workspace User](actions/add-workspace-user.md) | create |  |
| [Delete Workspace User](actions/delete-workspace-user.md) | delete |  |
| [Update Workspace User](actions/update-workspace-user.md) | update |  |

