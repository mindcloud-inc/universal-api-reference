# U-ON: List Request Statuses

Retrieves request status records from U-ON.

```
POST https://connect.mindcloud.co/v2/universal/apps/uON/actions/list-request-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a U-ON `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uON/actions/list-request-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uON/actions/list-request-statuses/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "is_archive": "string",
      "is_cancel": "string",
      "is_confirmed": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | ID / ID |
| `is_archive` | string | Отправка заявки в архив? / Send request to archive? |
| `is_cancel` | string | Отмененные заявки / Cancel requests |
| `is_confirmed` | string | Подтвержденные заявки / Confirmed requests |
| `name` | string | Название / Name |

## Native endpoint

Through the native U-ON API, this operation is `GET /status.json` (base URL `https://api.u-on.ru/{key}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-request-statuses.md) for the provider-specific parameters and requirements.

