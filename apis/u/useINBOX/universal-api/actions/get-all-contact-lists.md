# UseINBOX: Get All Contact Lists

Retrieves contact lists from UseINBOX.

```
POST https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/get-all-contact-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UseINBOX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/get-all-contact-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/useINBOX/actions/get-all-contact-lists/run', {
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
      "createTime": "2026-05-07T12:00:00.000Z",
      "groupId": "string",
      "id": "string",
      "legislation": 1,
      "listName": "Ava Chen",
      "updateTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createTime` | date |  |
| `groupId` | string |  |
| `id` | string |  |
| `legislation` | number |  |
| `listName` | string |  |
| `updateTime` | date |  |

## Native endpoint

Through the native UseINBOX API, this operation is `GET /inbox/v1/contactlists` (base URL `https://useapi.useinbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-contact-lists.md) for the provider-specific parameters and requirements.

