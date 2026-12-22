# SuperSend: Get Deliverability Summary

Retrieves the deliverability summary from SuperSend.

```
POST https://connect.mindcloud.co/v2/universal/apps/superSend/actions/get-deliverability-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superSend/actions/get-deliverability-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superSend/actions/get-deliverability-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | Team UUID (from list teams) |
| `windowDays` | number | no | Days to look back (1-90, default 30) Range: 1 to 90. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bounceByProvider": {},
      "placement": {},
      "recommendations": {},
      "summary": {},
      "targetMix": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounceByProvider` | object |  |
| `placement` | object |  |
| `recommendations` | object |  |
| `summary` | object |  |
| `targetMix` | object |  |

## Native endpoint

Through the native SuperSend API, this operation is `GET /intelligence/deliverability-summary` (base URL `https://api.supersend.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-deliverability-summary.md) for the provider-specific parameters and requirements.

