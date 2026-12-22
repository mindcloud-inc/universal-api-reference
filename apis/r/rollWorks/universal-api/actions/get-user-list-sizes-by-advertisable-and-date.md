# RollWorks: Get User List Sizes by Advertisable and Date

Retrieves user list sizes in RollWorks by advertisable and date.

```
POST https://connect.mindcloud.co/v2/universal/apps/rollWorks/actions/get-user-list-sizes-by-advertisable-and-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RollWorks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rollWorks/actions/get-user-list-sizes-by-advertisable-and-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rollWorks/actions/get-user-list-sizes-by-advertisable-and-date/run', {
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
      "results": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | object |  |

## Native endpoint

Through the native RollWorks API, this operation is `GET /user-lists/api/v1/userlists/advertisable` (base URL `https://services.adroll.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-list-sizes-by-advertisable-and-date.md) for the provider-specific parameters and requirements.

