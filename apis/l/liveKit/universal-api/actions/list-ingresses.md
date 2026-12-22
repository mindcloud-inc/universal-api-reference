# LiveKit: List Ingresses

Retrieves ingresses from LiveKit.

```
POST https://connect.mindcloud.co/v2/universal/apps/liveKit/actions/list-ingresses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LiveKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/liveKit/actions/list-ingresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/liveKit/actions/list-ingresses/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomName` | string | no |  |
| `ingressId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ],
      "next_page_token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | Ingress records matching the filter. |
| `next_page_token` | string | Token for the next page when returned. |

## Native endpoint

Through the native LiveKit API, this operation is `POST /twirp/livekit.Ingress/ListIngress` (base URL `{{credentials.livekitUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ingresses.md) for the provider-specific parameters and requirements.

