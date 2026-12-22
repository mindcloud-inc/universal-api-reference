# Maildrip: Get UTM attribution breakdown for an opt-in page's signups



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-utm-attribution-breakdown-for-an-opt-in-page-s-signups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-utm-attribution-breakdown-for-an-opt-in-page-s-signups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-utm-attribution-breakdown-for-an-opt-in-page-s-signups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageId` | string | yes | ID of the opt-in page |

## Response

```json
{
  "success": true,
  "data": [
    {
      "by_campaign": [
        {}
      ],
      "by_medium": [
        {}
      ],
      "by_source": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `by_campaign` | array<object> |  |
| `by_medium` | array<object> |  |
| `by_source` | array<object> |  |
| `total` | number | Total signup events recorded for this opt-in page |

## Native endpoint

Through the native Maildrip API, this operation is `GET /api/v1/opt-in-pages/{pageId}/stats/utm` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-utm-attribution-breakdown-for-an-opt-in-page-s-signups.md) for the provider-specific parameters and requirements.

