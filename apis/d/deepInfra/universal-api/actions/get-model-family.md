# Deep Infra: Get Model Family



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-model-family/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-model-family/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "familyName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-model-family/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "familyName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `familyName` | string | yes | Model family name from the model family URL path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "models": {
        "model_name": "Ava Chen"
      },
      "name": "Ava Chen",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Model family description. |
| `models` | array<object> | Models in this family when returned. |
| `models.model_name` | string | Model identifier in the family. |
| `name` | string | Model family slug. |
| `title` | string | Model family display title. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /model-families/:family_name` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-model-family.md) for the provider-specific parameters and requirements.

