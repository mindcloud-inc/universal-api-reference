# RotaCloud: List Day Notes

Lists day notes in RotaCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/list-day-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RotaCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/list-day-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "start": "string",
    "end": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/list-day-notes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "start": "string",
      "end": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | string | yes | Start date for the day-note window in YYYY-MM-DD format. |
| `end` | string | yes | End date for the day-note window in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end_date": "string",
      "id": 1,
      "locations": [
        1
      ],
      "message": "string",
      "start_date": "string",
      "title": "string",
      "visible_employees": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end_date` | string |  |
| `id` | number |  |
| `locations` | array<number> |  |
| `message` | string |  |
| `start_date` | string |  |
| `title` | string |  |
| `visible_employees` | boolean |  |

## Native endpoint

Through the native RotaCloud API, this operation is `GET /v1/day_notes` (base URL `https://api.rotacloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-day-notes.md) for the provider-specific parameters and requirements.

