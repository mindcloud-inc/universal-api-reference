# Gainium: Get Bot Schema Definition



```
POST https://connect.mindcloud.co/v2/universal/apps/gainium/actions/get-bot-schema-definition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gainium `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gainium/actions/get-bot-schema-definition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botType": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gainium/actions/get-bot-schema-definition/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botType": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botType` | list | yes | Bot type. One of: `0`, `1`, `2`. |
| `section` | string | no | Return only one schema section. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Gainium API returns.

## Native endpoint

Through the native Gainium API, this operation is `GET /api/v2/discovery/bots/:botType` (base URL `https://api.gainium.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bot-schema-definition.md) for the provider-specific parameters and requirements.

