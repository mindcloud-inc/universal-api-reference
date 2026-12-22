# Zubie: Update Schedule

Updates an existing schedule in Zubie.

```
POST https://connect.mindcloud.co/v2/universal/apps/zubie/actions/update-schedule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zubie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zubie/actions/update-schedule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "periods[]": [
      {}
    ],
    "schedule_key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zubie/actions/update-schedule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "periods[]": [{}],
      "schedule_key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `periods[]` | array<object> | yes | List of schedule periods. |
| `schedule_key` | string | yes | Unique schedule key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "key": "string",
      "name": "Ava Chen",
      "periods": [
        {}
      ],
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `key` | string |  |
| `name` | string |  |
| `periods` | array<object> |  |
| `updated` | string |  |

## Native endpoint

Through the native Zubie API, this operation is `POST /schedule/{schedule_key}` (base URL `https://api.zubiecar.com/api/v2/zinc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-schedule.md) for the provider-specific parameters and requirements.

