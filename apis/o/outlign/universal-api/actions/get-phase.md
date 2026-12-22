# Outlign: Get Phase

Retrieves a specific phase from Outlign.

```
POST https://connect.mindcloud.co/v2/universal/apps/outlign/actions/get-phase/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Outlign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/outlign/actions/get-phase/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/outlign/actions/get-phase/run', {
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
| `id` | number | yes | The phase ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "client": {
          "id": 1,
          "title": "string"
        },
        "company": {
          "id": 1,
          "title": "string"
        },
        "createdAt": "string",
        "dueDate": "string",
        "id": 1,
        "isInternal": true,
        "order": 1,
        "project": {
          "id": 1,
          "title": "string"
        },
        "title": "string",
        "updatedAt": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.client.id` | number |  |
| `data.client.title` | string |  |
| `data.company.id` | number |  |
| `data.company.title` | string |  |
| `data.createdAt` | string |  |
| `data.dueDate` | string |  |
| `data.id` | number |  |
| `data.isInternal` | boolean |  |
| `data.order` | number |  |
| `data.project.id` | number |  |
| `data.project.title` | string |  |
| `data.title` | string |  |
| `data.updatedAt` | string |  |

## Native endpoint

Through the native Outlign API, this operation is `GET /phases/:id` (base URL `https://go.outlign.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-phase.md) for the provider-specific parameters and requirements.

