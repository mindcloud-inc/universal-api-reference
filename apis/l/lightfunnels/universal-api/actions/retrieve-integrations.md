# Lightfunnels: Retrieve Integrations



```
POST https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/retrieve-integrations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightfunnels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/retrieve-integrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/retrieve-integrations/run', {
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
      "account": {
        "integrations": [
          {
            "id": "string",
            "type": "string",
            "url": "https://example.com"
          }
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | object | Account root. |
| `account.integrations` | array<object> | Installed integrations. |
| `account.integrations[].id` | string | Integration id. |
| `account.integrations[].type` | string | Integration type. |
| `account.integrations[].url` | string | Integration url. |

## Native endpoint

Through the native Lightfunnels API, this operation is `POST /api/v2` (base URL `https://services.lightfunnels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-integrations.md) for the provider-specific parameters and requirements.

