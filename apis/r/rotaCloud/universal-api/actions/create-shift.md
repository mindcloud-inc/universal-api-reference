# RotaCloud: Create Shift

Creates a shift in RotaCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/create-shift/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RotaCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/create-shift/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "end_time": 1,
    "location": 1,
    "start_time": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/create-shift/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "end_time": 1,
      "location": 1,
      "start_time": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `end_time` | number | yes | Shift end time as a Unix timestamp. |
| `location` | number | yes | Location ID for the shift. |
| `start_time` | number | yes | Shift start time as a Unix timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true,
      "end_time": 1,
      "id": 1,
      "location": 1,
      "notes": "string",
      "open": true,
      "published": true,
      "role": 1,
      "start_time": 1,
      "user": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean |  |
| `end_time` | number |  |
| `id` | number |  |
| `location` | number |  |
| `notes` | string |  |
| `open` | boolean |  |
| `published` | boolean |  |
| `role` | number |  |
| `start_time` | number |  |
| `user` | number |  |

## Native endpoint

Through the native RotaCloud API, this operation is `POST /v1/shifts` (base URL `https://api.rotacloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-shift.md) for the provider-specific parameters and requirements.

