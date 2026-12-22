# <img src="https://images.mindcloud.co/apps/icons/fluxguard-icon_1774893496429.png" alt="Fluxguard logo" width="28" height="28"> Fluxguard: Universal API

Monitor website changes and manage monitored pages and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fluxguard/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fluxguard.com
- **Vendor API docs:** https://fluxguard.com/how-to-guides/use-our-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Data](actions/get-account-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/get-account-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Data](actions/get-account-data.md) | read | Retrieves your Fluxguard account attributes. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site Category](actions/create-site-category.md) | create | Creates a new site category in Fluxguard. |
| [List Categories](actions/list-categories.md) | read | Retrieves all categories from your Fluxguard account. |

### Crawl

| Action | Operation | Description |
| --- | --- | --- |
| [Initiate Crawl](actions/initiate-crawl.md) | create | Initiates a crawl for a Fluxguard monitoring session. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Add Page](actions/add-page.md) | create | Adds a new page for monitoring in Fluxguard. |
| [Delete Page](actions/delete-page.md) | delete | Deletes a monitored page from Fluxguard. |
| [Get Page Data](actions/get-page-data.md) | read | Retrieves data for a monitored page from Fluxguard. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Site](actions/delete-site.md) | delete | Deletes a site and its monitoring data from Fluxguard. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Fluxguard. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Fluxguard. |
| [Get Sample Webhook](actions/get-sample-webhook.md) | read | Retrieves a sample webhook payload from Fluxguard. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves your Fluxguard webhooks. |

