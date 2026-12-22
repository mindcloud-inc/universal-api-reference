# Raven Tools: List Links

Retrieves links for a domain in Raven Tools.

```
POST https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/list-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raven Tools `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/list-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "mindcloud.co"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/list-links/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "mindcloud.co"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | The domain to inspect for link records. Default: `codex-raven-tools-verify-20260408.example`. Example: `mindcloud.co`. |
| `tag` | string | no | Optional tag used to filter returned links. Example: `blogs`. |
| `limit` | string | no | Optional number of links to return. Raven defaults to 100 and allows up to 1000. Example: `100`. |
| `offset` | string | no | Optional offset for paginated link retrieval. Example: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact_email": "ava@example.com",
      "contact_name": "Ava Chen",
      "cost_frequency": "string",
      "cost_type": "string",
      "date_added": "string",
      "end_date": "string",
      "group_id": "string",
      "link_cost": "https://example.com",
      "link_id": "https://example.com",
      "link_status": "https://example.com",
      "link_text": "https://example.com",
      "link_type": "https://example.com",
      "link_url": "https://example.com",
      "payment_method": "string",
      "payment_reference": "string",
      "start_date": "string",
      "tags": "string",
      "user_id": "string",
      "user_name": "Ava Chen",
      "website_domain": "string",
      "website_type": "string",
      "website_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact_email` | string |  |
| `contact_name` | string |  |
| `cost_frequency` | string |  |
| `cost_type` | string |  |
| `date_added` | string |  |
| `end_date` | string |  |
| `group_id` | string |  |
| `link_cost` | string |  |
| `link_id` | string |  |
| `link_status` | string |  |
| `link_text` | string |  |
| `link_type` | string |  |
| `link_url` | string |  |
| `payment_method` | string |  |
| `payment_reference` | string |  |
| `start_date` | string |  |
| `tags` | string |  |
| `user_id` | string |  |
| `user_name` | string |  |
| `website_domain` | string |  |
| `website_type` | string |  |
| `website_url` | string |  |

## Native endpoint

Through the native Raven Tools API, this operation is `GET /api` (base URL `https://api.raventools.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-links.md) for the provider-specific parameters and requirements.

