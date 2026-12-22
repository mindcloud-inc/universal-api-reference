# TouchBasePro: Get Subscriber

Retrieves subscriber details from your TouchBasePro account.

```
POST https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TouchBasePro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-subscriber/run', {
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
      "consentToTrack": "string",
      "customFields": [
        [
          {}
        ]
      ],
      "date": "2026-05-07T12:00:00.000Z",
      "emailAddress": "ava@example.com",
      "name": "Ava Chen",
      "readsEmailWith": "ava@example.com",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `consentToTrack` | string |  |
| `customFields[]` | array<object> |  |
| `customFields[].key` | string |  |
| `customFields[].value` | string |  |
| `date` | date |  |
| `emailAddress` | string |  |
| `name` | string |  |
| `readsEmailWith` | string |  |
| `state` | string |  |

## Native endpoint

Through the native TouchBasePro API, this operation is `GET /email/subscribers/{listId}?email={email}&includetrackingpreference={includetrackingpreference}` (base URL `https://api.touchbasepro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscriber.md) for the provider-specific parameters and requirements.

