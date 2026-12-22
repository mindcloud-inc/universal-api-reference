# Podscan: Get Sponsor Trend

Retrieves sponsor trend data from Podscan.

```
POST https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-sponsor-trend/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podscan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-sponsor-trend/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sponsor": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podscan/actions/get-sponsor-trend/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sponsor": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sponsor` | string | yes | The sponsor ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "period": "string",
      "sponsor_id": "string",
      "trend": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `period` | string |  |
| `sponsor_id` | string |  |
| `trend` | array<object> |  |

## Native endpoint

Through the native Podscan API, this operation is `GET /sponsors/{sponsor}/trend` (base URL `https://podscan.fm/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sponsor-trend.md) for the provider-specific parameters and requirements.

