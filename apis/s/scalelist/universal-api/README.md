# <img src="https://images.mindcloud.co/apps/icons/scalelist_1774977566933.png" alt="Scalelist logo" width="28" height="28"> Scalelist: Universal API

Find verified work emails and mobile numbers for prospects

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scalelist/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scalelist.com
- **Vendor API docs:** https://app.scalelist.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Find Email](actions/find-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scalelist/actions/find-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Find Email](actions/find-email.md) | read | Finds a contact email in Scalelist. |
| [Find Phone](actions/find-phone.md) | read | Finds a contact phone number in Scalelist. |

