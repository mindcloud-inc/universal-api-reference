# <img src="https://images.mindcloud.co/apps/icons/onceto_1774978967690.png" alt="Once.to logo" width="28" height="28"> Once.to: Universal API

Create short links and manage domains

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/onceto/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://once.to
- **Vendor API docs:** https://docs.once.to/en/api/v1/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onceto/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain](actions/get-domain.md) | read | Retrieves a domain from Once.to. |
| [List Domains](actions/list-domains.md) | read | Retrieves all domains from Once.to. |
| [Update Domain Settings](actions/update-domain-settings.md) | update | Updates an existing domain in Once.to. |

### Short Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Short Link](actions/create-short-link.md) | create | Creates a new short link in Once.to. |
| [Get Link](actions/get-link.md) | read | Retrieves a short link from Once.to. |
| [List Links](actions/list-links.md) | read | Retrieves all short links from Once.to. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Once.to. |

