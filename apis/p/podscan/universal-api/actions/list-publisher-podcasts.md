# Podscan: List Publisher Podcasts

Retrieves podcasts for a publisher from Podscan.

```
POST https://connect.mindcloud.co/v2/universal/apps/podscan/actions/list-publisher-podcasts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podscan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podscan/actions/list-publisher-podcasts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publisherId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podscan/actions/list-publisher-podcasts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publisherId": "string",
      "publisherId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `publisherId` | string | yes | The publisher ID. |
| `publisherId` | string | yes | The publisher ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {},
      "podcasts": [
        {}
      ],
      "publisher": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination` | object |  |
| `podcasts` | array<object> |  |
| `publisher` | object |  |

## Native endpoint

Through the native Podscan API, this operation is `GET /publishers/{publisherId}/podcasts` (base URL `https://podscan.fm/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-publisher-podcasts.md) for the provider-specific parameters and requirements.

