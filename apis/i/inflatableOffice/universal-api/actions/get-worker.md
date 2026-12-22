# InflatableOffice: Get Worker

Retrieves a worker from InflatableOffice.

```
POST https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/get-worker/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InflatableOffice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/get-worker/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workerId": "13687"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/get-worker/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workerId": "13687"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workerId` | number | yes | Worker ID to retrieve. Example: `13687`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approved": "string",
      "cphone": "string",
      "email": "ava@example.com",
      "firstname": "Ava",
      "href": "string",
      "id": "string",
      "lastname": "Chen",
      "name": "Ava Chen",
      "positions": [
        "string"
      ],
      "state": "string",
      "wuname": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approved` | string |  |
| `cphone` | string |  |
| `email` | string |  |
| `firstname` | string |  |
| `href` | string |  |
| `id` | string |  |
| `lastname` | string |  |
| `name` | string |  |
| `positions[]` | string |  |
| `state` | string |  |
| `wuname` | string |  |

## Native endpoint

Through the native InflatableOffice API, this operation is `GET /workers/:workerId` (base URL `https://rental.software/api6`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-worker.md) for the provider-specific parameters and requirements.

