# mittwald: Get Ingress

Retrieves ingress from mittwald API.

```
POST https://connect.mindcloud.co/v2/universal/apps/mittwaldAPI/actions/get-ingress/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a mittwald `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mittwaldAPI/actions/get-ingress/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ingressId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mittwaldAPI/actions/get-ingress/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ingressId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ingressId` | string | yes | Ingress ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hostname": "Ava Chen",
      "id": "string",
      "target": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hostname` | string |  |
| `id` | string |  |
| `target` | string |  |

## Native endpoint

Through the native mittwald API, this operation is `GET /v2/ingresses/:ingressId` (base URL `https://api.mittwald.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ingress.md) for the provider-specific parameters and requirements.

