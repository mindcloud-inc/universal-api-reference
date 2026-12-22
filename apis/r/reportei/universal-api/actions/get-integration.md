# Reportei: Get Integration

Retrieves an integration from Reportei.

```
POST https://connect.mindcloud.co/v2/universal/apps/reportei/actions/get-integration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reportei `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reportei/actions/get-integration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reportei/actions/get-integration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID da integração. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "integration": {
        "id": 1,
        "name": "Ava Chen",
        "project_id": 1,
        "slug": "string",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `integration.id` | number | Integration identifier |
| `integration.name` | string | Integration name |
| `integration.project_id` | number | Project identifier |
| `integration.slug` | string | Integration slug |
| `integration.status` | string | Integration status |

## Native endpoint

Through the native Reportei API, this operation is `GET /integrations/:id` (base URL `https://app.reportei.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-integration.md) for the provider-specific parameters and requirements.

