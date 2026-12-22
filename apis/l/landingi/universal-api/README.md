# <img src="https://images.mindcloud.co/apps/icons/landingi_1773670528889.png" alt="Landingi logo" width="28" height="28"> Landingi: Universal API

Create and monitor programmatic landing page processes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/landingi/latest
- **Category:** Marketing
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://landingi.com/
- **Vendor API docs:** https://api.landingi.com/v2/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Programmatic Processes](actions/list-programmatic-processes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landingi/actions/list-programmatic-processes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (4)

### Programmatic Landing Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Landing Pages for Programmatic Process](actions/list-landing-pages-for-programmatic-process.md) | read | Retrieves landing pages for a Landingi programmatic process. |

### Programmatic Process

| Action | Operation | Description |
| --- | --- | --- |
| [Get Programmatic Process](actions/get-programmatic-process.md) | read | Retrieves a programmatic process from Landingi by UUID. |
| [List Programmatic Processes](actions/list-programmatic-processes.md) | read | Retrieves programmatic landing page processes from Landingi. |
| [Start Programmatic Process](actions/start-programmatic-process.md) | create | Starts a programmatic landing page process in Landingi. |

