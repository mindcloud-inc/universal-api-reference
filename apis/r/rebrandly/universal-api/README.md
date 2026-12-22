# <img src="https://images.mindcloud.co/apps/icons/rebrandly_1776877029641.png" alt="Rebrandly logo" width="28" height="28"> Rebrandly: Universal API

Create, manage, and analyze branded short links

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rebrandly/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rebrandly.com/
- **Vendor API docs:** https://developers.rebrandly.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves details for the current Rebrandly account. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Details](actions/get-domain-details.md) | read | Retrieves details for a domain in Rebrandly. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from Rebrandly. |

### Domain Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Domains](actions/count-domains.md) | read | Retrieves the number of domains in Rebrandly. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Tag To Link](actions/attach-tag-to-link.md) | update | Attaches a tag to a link in Rebrandly. |
| [Create Link](actions/create-link.md) | create | Creates a new link in Rebrandly. |
| [Delete Link](actions/delete-link.md) | delete | Deletes an existing link from Rebrandly. |
| [Detach Tag From Link](actions/detach-tag-from-link.md) | update | Detaches a tag from a link in Rebrandly. |
| [Get Link Details](actions/get-link-details.md) | read | Retrieves details for a link in Rebrandly. |
| [List Links](actions/list-links.md) | read | Retrieves links from Rebrandly. |
| [Update Link](actions/update-link.md) | update | Updates an existing link in Rebrandly. |

### Link Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Links](actions/count-links.md) | read | Retrieves the number of links in Rebrandly. |

### Opengraph

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link OpenGraph](actions/get-link-open-graph.md) | read | Retrieves OpenGraph metadata for a link in Rebrandly. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Preset](actions/create-preset.md) | create | Creates a preset for a template in Rebrandly. |
| [Create Query Parameter](actions/create-query-parameter.md) | create | Creates a query parameter for a template in Rebrandly. |
| [Delete Preset](actions/delete-preset.md) | delete | Deletes a preset from a template in Rebrandly. |
| [Delete Query Parameter](actions/delete-query-parameter.md) | delete | Deletes a query parameter from a template in Rebrandly. |
| [List Presets](actions/list-presets.md) | read | Retrieves presets for a template in Rebrandly. |
| [List Query Parameters](actions/list-query-parameters.md) | read | Retrieves query parameters for a template in Rebrandly. |
| [Populate Preset](actions/populate-preset.md) | update | Populates a preset for a template in Rebrandly. |
| [Update Query Parameter](actions/update-query-parameter.md) | update | Updates a query parameter for a template in Rebrandly. |

### Script

| Action | Operation | Description |
| --- | --- | --- |
| [List Scripts](actions/list-scripts.md) | read | Retrieves scripts from Rebrandly. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Rebrandly. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Rebrandly. |
| [Get Tag Details](actions/get-tag-details.md) | read | Retrieves details for a tag in Rebrandly. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Rebrandly. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Rebrandly. |

### Tag Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Tags](actions/count-tags.md) | read | Retrieves the number of tags in Rebrandly. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves query string templates from Rebrandly. |

### Traffic Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Traffic Rules](actions/list-traffic-rules.md) | read | Retrieves traffic rules for a link in Rebrandly. |

