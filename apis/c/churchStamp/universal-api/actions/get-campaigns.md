# ChurchStamp: Get Campaigns

Retrieves a list of campaigns from ChurchStamp.

```
POST https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChurchStamp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-campaigns/run', {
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
      "_id": "string",
      "Address": "string",
      "Design_id": "string",
      "Name": "Ava Chen",
      "Return URL": "https://example.com",
      "User": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `Address` | string |  |
| `Design_id` | string |  |
| `Name` | string |  |
| `Return URL` | string |  |
| `User` | string |  |

## Native endpoint

Through the native ChurchStamp API, this operation is `GET /get-campaigns` (base URL `https://v2.churchstamp.com/api/1.1/wf`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaigns.md) for the provider-specific parameters and requirements.

