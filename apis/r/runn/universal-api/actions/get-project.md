# Runn: Get Project



```
POST https://connect.mindcloud.co/v2/universal/apps/runn/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Runn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runn/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runn/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Runn project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientId": 1,
      "id": 1,
      "isArchived": true,
      "name": "Ava Chen",
      "rateCardId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientId` | number | Associated client ID. |
| `id` | number | Project ID. |
| `isArchived` | boolean | Whether the project is archived. |
| `name` | string | Project name. |
| `rateCardId` | number | Associated rate card ID. |

## Native endpoint

Through the native Runn API, this operation is `GET /projects/{{projectId}}` (base URL `https://api.runn.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

