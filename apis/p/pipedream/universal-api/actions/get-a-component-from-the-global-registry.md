# Pipedream: Get a component from the global registry

Retrieves a registry component from Pipedream by key.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-a-component-from-the-global-registry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-a-component-from-the-global-registry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "componentKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-a-component-from-the-global-registry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "componentKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `componentKey` | string | yes | The registry component key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "codeHash": "string",
      "configurableProps": [
        {}
      ],
      "createdAt": 1,
      "id": "string",
      "name": "Ava Chen",
      "updatedAt": 1,
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `codeHash` | string |  |
| `configurableProps` | array<object> |  |
| `createdAt` | number |  |
| `id` | string |  |
| `name` | string |  |
| `updatedAt` | number |  |
| `version` | string |  |

## Native endpoint

Through the native Pipedream API, this operation is `GET /components/registry/{key}` (base URL `https://api.pipedream.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-component-from-the-global-registry.md) for the provider-specific parameters and requirements.

