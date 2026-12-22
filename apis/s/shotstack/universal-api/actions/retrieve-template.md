# Shotstack: Retrieve Template



```
POST https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/retrieve-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shotstack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/retrieve-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/retrieve-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Shotstack template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "response": {
        "id": "string",
        "name": "Ava Chen",
        "owner": "string",
        "template": {}
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Status message returned by Shotstack. |
| `response.id` | string | Template identifier. |
| `response.name` | string | Template name. |
| `response.owner` | string | Owner identifier for the template. |
| `response.template` | object | Template edit definition. |
| `success` | boolean | Whether the template retrieval succeeded. |

## Native endpoint

Through the native Shotstack API, this operation is `GET /edit/v1/templates/:id` (base URL `https://api.shotstack.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-template.md) for the provider-specific parameters and requirements.

