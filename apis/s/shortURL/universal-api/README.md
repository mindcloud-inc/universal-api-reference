# <img src="https://images.mindcloud.co/apps/icons/favicon-learn-microsoft-com-48x48-1_1778082777266.png" alt="Short URL logo" width="28" height="28"> Short URL: Universal API

Create, list, update, and delete Short URL App links across the official Short URL domains.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shortURL/latest
- **Category:** Marketing
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.shorturlapp.com
- **Vendor API docs:** https://learn.microsoft.com/en-us/connectors/shorturl/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortURL/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "baseDomain": "surl.link"
  }
}'
```

## Actions (5)

### Account Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read |  |

### Short Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Short URL](actions/create-short-url.md) | create | Creates a new short URL in Short URL. |
| [Delete Short URL](actions/delete-short-url.md) | delete | Deletes an existing short URL from Short URL. |
| [List Short URLs](actions/list-short-urls.md) | read | Retrieves short URLs from Short URL. |
| [Update Short URL](actions/update-short-url.md) | update | Updates an existing short URL in Short URL. |

