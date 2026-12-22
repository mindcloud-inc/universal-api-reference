# Wbiztool: List Message History

Retrieves WhatsApp message history from Wbiztool.

```
POST https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/list-message-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wbiztool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/list-message-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "string",
    "endDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/list-message-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "string",
      "endDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes | Start date in DD-MM-YYYY format. |
| `endDate` | string | yes | End date in DD-MM-YYYY format. |
| `page` | number | no | Results page number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": "string",
      "id": 1,
      "messageStatus": "string",
      "msgType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact` | string |  |
| `id` | number |  |
| `messageStatus` | string |  |
| `msgType` | string |  |

## Native endpoint

Through the native Wbiztool API, this operation is `POST /report/` (base URL `https://wbiztool.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-message-history.md) for the provider-specific parameters and requirements.

