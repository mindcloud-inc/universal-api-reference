# MindStudio: Load App

Retrieves app details from MindStudio.

```
POST https://connect.mindcloud.co/v2/universal/apps/mindStudio/actions/load-app/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MindStudio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindStudio/actions/load-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mindStudio/actions/load-app/run', {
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
      "apps": [
        {}
      ],
      "orgId": "string",
      "orgName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apps` | array<object> | Apps visible to the current MindStudio API key. |
| `orgId` | string | The organization ID associated with the API key. |
| `orgName` | string | The organization name associated with the API key. |

## Native endpoint

Through the native MindStudio API, this operation is `GET /apps/load` (base URL `https://api.mindstudio.ai/developer/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/load-app.md) for the provider-specific parameters and requirements.

