# LeadDyno: Generate Affiliate Sign-In Link

Generates a time-limited sign-in link for an affiliate in LeadDyno.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/generate-affiliate-sign-in-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LeadDyno `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/generate-affiliate-sign-in-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadDyno/actions/generate-affiliate-sign-in-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The affiliate ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliate_id": 1,
      "expires_at": "string",
      "expires_in_seconds": 1,
      "sign_in_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliate_id` | number |  |
| `expires_at` | string |  |
| `expires_in_seconds` | number |  |
| `sign_in_url` | string |  |

## Native endpoint

Through the native LeadDyno API, this operation is `POST /affiliates/:id/sign_in_link` (base URL `https://api.leaddyno.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-affiliate-sign-in-link.md) for the provider-specific parameters and requirements.

