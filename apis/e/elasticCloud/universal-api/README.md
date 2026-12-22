# <img src="https://images.mindcloud.co/apps/icons/56da639b-d03a-4800-b4d4-e42dc86af7c8_1776287391790.png" alt="Elastic Cloud logo" width="28" height="28"> Elastic Cloud: Universal API

Manage Elastic Cloud deployments, templates, extensions, and traffic filters

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/elasticCloud/latest
- **Category:** IT Operations / DevOps
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.elastic.co/cloud
- **Vendor API docs:** https://www.elastic.co/docs/api/doc/cloud/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Deployments](actions/list-deployments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/list-deployments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Certificate Authority

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deployment Certificate Authority](actions/get-deployment-certificate-authority.md) | read | Retrieves a deployment certificate authority from Elastic Cloud. |

### Deployment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deployment](actions/create-deployment.md) | create | Creates a new deployment in Elastic Cloud. |
| [Get Deployment](actions/get-deployment.md) | read | Retrieves a deployment from Elastic Cloud. |
| [List Deployments](actions/list-deployments.md) | read | Retrieves deployments from Elastic Cloud. |
| [Restore Deployment](actions/restore-deployment.md) | update | Restores a shutdown deployment in Elastic Cloud. |
| [Search Deployments](actions/search-deployments.md) | read | Finds deployments in Elastic Cloud by query. |
| [Shut Down Deployment](actions/shutdown-deployment.md) | update | Shuts down a deployment in Elastic Cloud. |
| [Update Deployment](actions/update-deployment.md) | update | Updates an existing deployment in Elastic Cloud. |

### Deployment Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deployment Tags](actions/get-deployment-tags.md) | read | Retrieves deployment tags from Elastic Cloud. |
| [Set Deployment Tags](actions/set-deployment-tags.md) | update | Updates deployment tags in Elastic Cloud. |

### Deployment Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deployment Template](actions/get-deployment-template.md) | read | Retrieves a deployment template from Elastic Cloud. |
| [List Deployment Templates](actions/list-deployment-templates.md) | read | Retrieves deployment templates from Elastic Cloud. |

### Extension

| Action | Operation | Description |
| --- | --- | --- |
| [Create Extension](actions/create-extension.md) | create | Creates a new extension in Elastic Cloud. |
| [Delete Extension](actions/delete-extension.md) | delete | Deletes an existing extension from Elastic Cloud. |
| [Get Extension](actions/get-extension.md) | read | Retrieves an extension from Elastic Cloud. |
| [List Extensions](actions/list-extensions.md) | read | Retrieves extensions from Elastic Cloud. |
| [Update Extension](actions/update-extension.md) | update | Updates an existing extension in Elastic Cloud. |
| [Upload Extension](actions/upload-extension.md) | update | Uploads an extension archive to Elastic Cloud. |

### Traffic Filter Ruleset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Traffic Filter Ruleset](actions/create-traffic-filter-ruleset.md) | create | Creates a new traffic filter ruleset in Elastic Cloud. |
| [Delete Traffic Filter Ruleset](actions/delete-traffic-filter-ruleset.md) | delete | Deletes an existing traffic filter ruleset from Elastic Cloud. |
| [Get Traffic Filter Ruleset](actions/get-traffic-filter-ruleset.md) | read | Retrieves a traffic filter ruleset from Elastic Cloud. |
| [List Traffic Filter Rulesets](actions/list-traffic-filter-rulesets.md) | read | Retrieves traffic filter rulesets from Elastic Cloud. |
| [Update Traffic Filter Ruleset](actions/update-traffic-filter-ruleset.md) | update | Updates an existing traffic filter ruleset in Elastic Cloud. |

### Upgrade Assistant Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deployment Upgrade Assistant Status](actions/get-deployment-upgrade-assistant-status.md) | read | Retrieves deployment upgrade assistant status from Elastic Cloud. |

