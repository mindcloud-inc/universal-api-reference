# Sonderplan: Get Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sonderplan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-projects/run', {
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
      "code": "string",
      "colorBackground": "string",
      "colorText": "string",
      "description": "string",
      "end": 1,
      "id": 1,
      "name": "Ava Chen",
      "parentFolderId": 1,
      "private": true,
      "start": 1,
      "statusId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `colorBackground` | string |  |
| `colorText` | string |  |
| `description` | string |  |
| `end` | number |  |
| `id` | number |  |
| `name` | string |  |
| `parentFolderId` | number |  |
| `private` | boolean |  |
| `start` | number |  |
| `statusId` | number |  |

## Native endpoint

Through the native Sonderplan API, this operation is `GET /project` (base URL `https://api.sonderplan.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-projects.md) for the provider-specific parameters and requirements.

