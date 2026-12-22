# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-08-as-09_1775651547816.png" alt="RealMail logo" width="28" height="28"> RealMail: Universal API

Validate email addresses with RealMail using their official verification API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/realMail/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.realmail.dev
- **Vendor API docs:** https://www.realmail.dev/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Email](actions/validate-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realMail/actions/validate-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "email@domain.com"
  }
}'
```

## Actions (1)

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Validates an email address with RealMail. |

