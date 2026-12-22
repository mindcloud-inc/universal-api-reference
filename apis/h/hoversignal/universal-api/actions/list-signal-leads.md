# Hoversignal: List Signal Leads



```
POST https://connect.mindcloud.co/v2/universal/apps/hoversignal/actions/list-signal-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hoversignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoversignal/actions/list-signal-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hoversignal/actions/list-signal-leads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "leads": [
        {
          "discount": 1,
          "email": "ava@example.com",
          "id": 1,
          "phone": "string",
          "signalId": 1,
          "url": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `leads` | array<object> | The list of leads captured by Hoversignal signals. |
| `leads[].discount` | number | The captured discount amount when available. |
| `leads[].email` | string | The captured lead email address when available. |
| `leads[].id` | number | The lead identifier. |
| `leads[].phone` | string | The captured lead phone number when available. |
| `leads[].signalId` | number | The identifier of the signal that captured the lead. |
| `leads[].url` | string | The page URL where the lead was captured. |

## Native endpoint

Through the native Hoversignal API, this operation is `GET /api/v1/leads` (base URL `https://app.hoversignal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-signal-leads.md) for the provider-specific parameters and requirements.

