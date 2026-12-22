# Ziflow: List Integrations

Retrieves integrations from your Ziflow account.

```
POST https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-integrations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ziflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-integrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-integrations/run', {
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
      "application_key": "string",
      "description": "string",
      "name": "Ava Chen",
      "settings": {
        "integration_properties_enabled": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `application_key` | string |  |
| `description` | string |  |
| `name` | string |  |
| `settings.integration_properties_enabled` | string |  |

## Native endpoint

Through the native Ziflow API, this operation is `GET /integrations` (base URL `https://api.ziflow.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-integrations.md) for the provider-specific parameters and requirements.

