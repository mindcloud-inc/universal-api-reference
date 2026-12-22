# Clarifai: Create Concepts

Creates concepts in Clarifai.

```
POST https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/create-concepts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clarifai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/create-concepts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "concepts[]": [
      {}
    ],
    "concepts[].id": "string",
    "concepts[].name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/create-concepts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
      "concepts[]": [{}],
      "concepts[].id": "string",
      "concepts[].name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Clarifai app ID. |
| `concepts[]` | array<object> | yes | Concepts to create. |
| `concepts[].id` | string | yes | Concept ID. |
| `concepts[].name` | string | yes | Concept name. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Clarifai API returns.

## Native endpoint

Through the native Clarifai API, this operation is `POST /v2/users/me/apps/:appId/concepts` (base URL `https://api.clarifai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-concepts.md) for the provider-specific parameters and requirements.

