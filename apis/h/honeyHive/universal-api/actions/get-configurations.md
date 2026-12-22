# HoneyHive: Get Configurations

Retrieves a list of configurations from HoneyHive.

```
POST https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-configurations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoneyHive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-configurations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-configurations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | Project name for configuration. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "env": [
        "string"
      ],
      "id": "string",
      "name": "Ava Chen",
      "parameters": {
        "callType": "string",
        "forceFunction": {},
        "functionCallParams": "string",
        "hyperparameters": {},
        "model": "string",
        "responseFormat": {},
        "selectedFunctions": [
          {}
        ]
      },
      "project": "string",
      "provider": "string",
      "type": "string",
      "userProperties": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `env` | array<string> |  |
| `id` | string |  |
| `name` | string |  |
| `parameters` | object |  |
| `parameters.callType` | string |  |
| `parameters.forceFunction` | object |  |
| `parameters.functionCallParams` | string |  |
| `parameters.hyperparameters` | object |  |
| `parameters.model` | string |  |
| `parameters.responseFormat` | object |  |
| `parameters.selectedFunctions` | array<object> |  |
| `project` | string |  |
| `provider` | string |  |
| `type` | string |  |
| `userProperties` | object |  |

## Native endpoint

Through the native HoneyHive API, this operation is `GET /configurations` (base URL `https://api.honeyhive.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-configurations.md) for the provider-specific parameters and requirements.

