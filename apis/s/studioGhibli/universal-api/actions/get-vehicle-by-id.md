# Studio Ghibli: Get Vehicle by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/studioGhibli/actions/get-vehicle-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Studio Ghibli `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/studioGhibli/actions/get-vehicle-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/studioGhibli/actions/get-vehicle-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Resource UUID documented by the provider. |
| `fields` | string | no | Optional comma-separated list of response fields documented by the provider. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "films": [
        "string"
      ],
      "id": "string",
      "length": "string",
      "name": "Ava Chen",
      "pilot": "string",
      "url": "https://example.com",
      "vehicle_class": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Vehicle description. |
| `films` | array<string> | Related film URLs. |
| `id` | string | Provider UUID. |
| `length` | string | Provider length string. |
| `name` | string | Vehicle name. |
| `pilot` | string | Related person URL. |
| `url` | string | Canonical resource URL. |
| `vehicle_class` | string | Native vehicle class. |

## Native endpoint

Through the native Studio Ghibli API, this operation is `GET /vehicles/:id` (base URL `https://ghibliapi.vercel.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-vehicle-by-id.md) for the provider-specific parameters and requirements.

