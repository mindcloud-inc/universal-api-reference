# Open Notify: Get People Currently in Space



```
POST https://connect.mindcloud.co/v2/universal/apps/openNotify/actions/get-people-currently-in-space/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Notify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openNotify/actions/get-people-currently-in-space/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openNotify/actions/get-people-currently-in-space/run', {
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
      "message": "string",
      "number": 1,
      "people": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider operation status. |
| `number` | number | Current number of people in space. |
| `people` | array<object> | People currently in space, each with name and craft. |

## Native endpoint

Through the native Open Notify API, this operation is `GET /astros.json` (base URL `http://api.open-notify.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-people-currently-in-space.md) for the provider-specific parameters and requirements.

