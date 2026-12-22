# Crawlbase: Get User Agents

Retrieves random user-agent strings from Crawlbase.

```
POST https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-user-agents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crawlbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-user-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-user-agents/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `device` | list | no | Optional device category for random user agents: desktop or mobile. One of: `0`, `1`. |
| `size` | number | no | Optional number of user agents to return. Crawlbase documents a maximum of 10 and default of 1. Example: `3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agents": [
        "string"
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agents` | array<string> | Random user agents returned by Crawlbase. |
| `success` | boolean | Whether the request succeeded. |

## Native endpoint

Through the native Crawlbase API, this operation is `GET /user_agents` (base URL `https://api.crawlbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-agents.md) for the provider-specific parameters and requirements.

