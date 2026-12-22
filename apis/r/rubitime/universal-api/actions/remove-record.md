# Rubitime: Remove Record

Deletes an existing record from Rubitime.

```
POST https://connect.mindcloud.co/v2/universal/apps/rubitime/actions/remove-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rubitime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rubitime/actions/remove-record/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rubitime/actions/remove-record/run', {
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
| `id` | number | yes | Rubitime record ID to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Provider result payload returned by Rubitime. |
| `message` | string | Provider message returned by Rubitime for the delete request. |
| `status` | string | Rubitime request status, typically ok or error. |

## Native endpoint

Through the native Rubitime API, this operation is `POST /remove-record` (base URL `https://rubitime.ru/api2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-record.md) for the provider-specific parameters and requirements.

