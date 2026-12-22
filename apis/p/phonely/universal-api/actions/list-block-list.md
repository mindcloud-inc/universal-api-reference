# Phonely: List Block List

Retrieves blocked phone numbers from Phonely.

```
POST https://connect.mindcloud.co/v2/universal/apps/phonely/actions/list-block-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Phonely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phonely/actions/list-block-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string",
    "agentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phonely/actions/list-block-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string",
      "agentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes |  |
| `agentId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blockList": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blockList` | array<string> | Blocked phone numbers for the selected agent. |

## Native endpoint

Through the native Phonely API, this operation is `GET /api/agent-block-list` (base URL `https://app.phonely.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-block-list.md) for the provider-specific parameters and requirements.

