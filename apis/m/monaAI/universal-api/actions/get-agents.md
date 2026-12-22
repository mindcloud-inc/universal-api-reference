# Mona AI: Get Agents

Retrieves agents from Mona AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-agents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mona AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-agents/run', {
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
| `category` | string | no | Filter agents by category. |
| `isActive` | boolean | no | Filter agents by active state. |
| `typeOfAgent` | string | no | Filter agents by type, such as multi. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": {
        "multi": 1,
        "single": 1,
        "total": 1,
        "workflow": 1
      },
      "data": [
        {}
      ],
      "grouped": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | object | Agent counts by type. |
| `count.multi` | number | Number of multi agents. |
| `count.single` | number | Number of single agents. |
| `count.total` | number | Total number of agents. |
| `count.workflow` | number | Number of workflow agents. |
| `data` | array<object> | Agent records returned by Mona. |
| `grouped` | object | Agents grouped by Mona agent type. |

## Native endpoint

Through the native Mona AI API, this operation is `POST /database/getAgentsFromDatabase` (base URL `https://api.mona-ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agents.md) for the provider-specific parameters and requirements.

