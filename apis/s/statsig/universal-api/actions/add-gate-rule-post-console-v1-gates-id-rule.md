# Statsig: Add Gate Rule

Adds gate rule in Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/add-gate-rule-post-console-v1-gates-id-rule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/add-gate-rule-post-console-v1-gates-id-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "name": "Ava Chen",
    "passPercentage": 1,
    "conditions": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/add-gate-rule-post-console-v1-gates-id-rule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "name": "Ava Chen",
      "passPercentage": 1,
      "conditions": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | id |
| `name` | string | yes | Request body field. |
| `passPercentage` | number | yes | Request body field. |
| `conditions` | list | yes | Request body field. |
| `environments` | list | no | Request body field. |
| `baseID` | string | no | Request body field. |
| `returnValue` | object | no | Request body field. |
| `completedAutomatedRollouts` | list | no | Request body field. |
| `pendingAutomatedRollouts` | list | no | Request body field. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `POST /console/v1/gates/{id}/rule` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-gate-rule-post-console-v1-gates-id-rule.md) for the provider-specific parameters and requirements.

