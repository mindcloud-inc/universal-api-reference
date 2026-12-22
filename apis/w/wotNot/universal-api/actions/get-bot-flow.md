# WotNot: Get Bot Flow

Retrieves a bot flow from WotNot.

```
POST https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/get-bot-flow/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WotNot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/get-bot-flow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/get-bot-flow/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | number | yes | WotNot bot ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string",
      "is_deployed": true,
      "last_deployed_at": "2026-05-07T12:00:00.000Z",
      "ok": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | Serialized bot flow JSON. |
| `is_deployed` | boolean | Whether the flow is deployed. |
| `last_deployed_at` | date | Last deployment timestamp. |
| `ok` | boolean | Whether the request succeeded. |

## Native endpoint

Through the native WotNot API, this operation is `GET /v1/bots/:bot_id/flow` (base URL `https://api.wotnot.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bot-flow.md) for the provider-specific parameters and requirements.

