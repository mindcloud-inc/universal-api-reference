# <img src="https://images.mindcloud.co/apps/icons/checkmk_1777062583406.png" alt="Checkmk logo" width="28" height="28"> Checkmk: Universal API

Checkmk is an infrastructure and application monitoring platform. This app wraps the Checkmk REST API for host, service, folder, group, downtime, acknowledgement, comment, metric, audit log, activation, and discovery workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/checkmk/latest
- **Category:** IT Operations / Observability
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://checkmk.com/
- **Vendor API docs:** https://docs.checkmk.com/latest/en/rest_api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Activation Run](actions/get-activation-run.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkmk/actions/get-activation-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activationId": "string"
  }
}'
```

## Actions (30)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Host Problems](actions/acknowledge-host-problems.md) | create | Creates host problem acknowledgements in Checkmk. |
| [Activate Changes](actions/activate-changes.md) | create | Starts a pending changes activation run in Checkmk. |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Checkmk. |
| [Create Host](actions/create-host.md) | create | Creates a new host in Checkmk. |
| [Create Host Downtime](actions/create-host-downtime.md) | create | Creates a host-related scheduled downtime in Checkmk. |
| [Create Host Group](actions/create-host-group.md) | create | Creates a new host group in Checkmk. |
| [Create Service Group](actions/create-service-group.md) | create | Creates a new service group in Checkmk. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an existing folder from Checkmk. |
| [Delete Host](actions/delete-host.md) | delete | Deletes an existing host from Checkmk. |
| [Delete Host Group](actions/delete-host-group.md) | delete | Deletes an existing host group from Checkmk. |
| [Get Activation Run](actions/get-activation-run.md) | read | Retrieves activation run details from Checkmk. |
| [Get API Version](actions/get-api-version.md) | read | Retrieves API version details from Checkmk. |
| [Get Folder](actions/get-folder.md) | read | Retrieves folder configuration details from Checkmk. |
| [Get Host Config](actions/get-host-config.md) | read | Retrieves host configuration details from Checkmk. |
| [Get Host Group](actions/get-host-group.md) | read | Retrieves host group details from Checkmk. |
| [List Audit Log](actions/list-audit-log.md) | read | Retrieves audit log entries from Checkmk. |
| [List Downtimes](actions/list-downtimes.md) | read | Retrieves scheduled downtime records from Checkmk. |
| [List Folder Hosts](actions/list-folder-hosts.md) | read | Retrieves host records from a Checkmk folder. |
| [List Folders](actions/list-folders.md) | read | Retrieves folder configuration records from Checkmk. |
| [List Host Configs](actions/list-host-configs.md) | read | Retrieves host configuration records from Checkmk. |
| [List Host Groups](actions/list-host-groups.md) | read | Retrieves host group records from Checkmk. |
| [List Host Services](actions/list-host-services.md) | read | Retrieves monitored service records for a Checkmk host. |
| [List Pending Changes](actions/list-pending-changes.md) | read | Retrieves pending change records from Checkmk. |
| [List Service Groups](actions/list-service-groups.md) | read | Retrieves service group records from Checkmk. |
| [List Services](actions/list-services.md) | read | Retrieves monitored service records from Checkmk. |
| [Move Host](actions/move-host.md) | update | Moves an existing host to another Checkmk folder. |
| [Rename Host](actions/rename-host.md) | update | Renames an existing host in Checkmk. |
| [Show Host Service](actions/show-host-service.md) | read | Retrieves monitored service details for a Checkmk host. |
| [Update Host](actions/update-host.md) | update | Updates an existing host in Checkmk. |
| [Update Host Group](actions/update-host-group.md) | update | Updates an existing host group in Checkmk. |

