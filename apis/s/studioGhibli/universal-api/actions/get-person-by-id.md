# Studio Ghibli: Get Person by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/studioGhibli/actions/get-person-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Studio Ghibli `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/studioGhibli/actions/get-person-by-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/studioGhibli/actions/get-person-by-id/run', {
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
      "age": "string",
      "eye_color": "string",
      "films": [
        "string"
      ],
      "gender": "string",
      "hair_color": "string",
      "id": "string",
      "name": "Ava Chen",
      "species": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `age` | string | Provider age value. |
| `eye_color` | string | Native eye-colour value. |
| `films` | array<string> | Related film URLs. |
| `gender` | string | Provider gender value. |
| `hair_color` | string | Native hair-colour value. |
| `id` | string | Provider UUID. |
| `name` | string | Person name. |
| `species` | string | Related species URL. |
| `url` | string | Canonical resource URL. |

## Native endpoint

Through the native Studio Ghibli API, this operation is `GET /people/:id` (base URL `https://ghibliapi.vercel.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-person-by-id.md) for the provider-specific parameters and requirements.

