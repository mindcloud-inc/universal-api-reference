# RD Station Marketing: List Emails



```
POST https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RD Station Marketing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-emails/run', {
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
      "items": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "id": 1,
          "isPredictiveSending": true,
          "leadsCount": 1,
          "name": "Ava Chen",
          "sendAt": "2026-05-07T12:00:00.000Z",
          "sendingIsImminent": true,
          "status": "string",
          "type": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z"
        }
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].createdAt` | date |  |
| `items[].id` | number |  |
| `items[].isPredictiveSending` | boolean |  |
| `items[].leadsCount` | number |  |
| `items[].name` | string |  |
| `items[].sendAt` | date |  |
| `items[].sendingIsImminent` | boolean |  |
| `items[].status` | string |  |
| `items[].type` | string |  |
| `items[].updatedAt` | date |  |
| `total` | number |  |

## Native endpoint

Through the native RD Station Marketing API, this operation is `GET /platform/emails` (base URL `https://api.rd.services`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-emails.md) for the provider-specific parameters and requirements.

