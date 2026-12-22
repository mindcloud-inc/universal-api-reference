# Nango: Get Integration (Config)



```
POST https://connect.mindcloud.co/v2/universal/apps/nango/actions/get-integration-config/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nango `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nango/actions/get-integration-config/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "providerConfigKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nango/actions/get-integration-config/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "providerConfigKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `providerConfigKey` | string | yes | The provider configuration key for the integration. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "config": {},
      "properties": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `config` | object |  |
| `properties` | object |  |

## Native endpoint

Through the native Nango API, this operation is `GET /config/:providerConfigKey` (base URL `https://api.nango.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-integration-config.md) for the provider-specific parameters and requirements.

