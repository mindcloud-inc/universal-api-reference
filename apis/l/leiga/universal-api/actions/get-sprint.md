# Leiga: Get Sprint

Retrieves detailed sprint information from Leiga.

```
POST https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-sprint/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leiga `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-sprint/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-sprint/run', {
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
| `id` | number | yes | Sprint ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "endDate": 1,
      "goal": "string",
      "id": 1,
      "name": "Ava Chen",
      "startDate": 1,
      "started": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endDate` | number |  |
| `goal` | string |  |
| `id` | number |  |
| `name` | string |  |
| `startDate` | number |  |
| `started` | number |  |
| `status` | number |  |

## Native endpoint

Through the native Leiga API, this operation is `GET /sprint/get` (base URL `https://app.leiga.com/openapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sprint.md) for the provider-specific parameters and requirements.

