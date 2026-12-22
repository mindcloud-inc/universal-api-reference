# <img src="https://images.mindcloud.co/apps/icons/email-verifier-api_1776258276382.png" alt="Email Verifier Api logo" width="28" height="28"> Email Verifier Api: Universal API

Real-time email verification and enrichment against Email Verifier API v2.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emailVerifierApi/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://emailverifierapi.com/
- **Vendor API docs:** https://emailverifierapi.com/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Email (GET)](actions/verify-email-get.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailVerifierApi/actions/verify-email-get/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "name@example.com"
  }
}'
```

## Actions (2)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email (GET)](actions/verify-email-get.md) | read |  |
| [Verify Email (POST)](actions/verify-email-post.md) | create |  |

