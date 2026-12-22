# <img src="https://images.mindcloud.co/apps/icons/favicon-developers-tiktok-com-48x48_1777045332367.png" alt="TikTok Accounts logo" width="28" height="28"> TikTok Accounts: Universal API

Read TikTok account profile information for authenticated users through TikTok Login Kit and Display API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tikTokAccounts/latest
- **Category:** Marketing / Social Media
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tiktok.com
- **Vendor API docs:** https://developers.tiktok.com/doc/tiktok-api-v2-get-user-info/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikTokAccounts/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields": "open_id,avatar_url,display_name"
  }
}'
```

## Actions (1)

### Tiktok User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves profile information for the authenticated user in TikTok. |

