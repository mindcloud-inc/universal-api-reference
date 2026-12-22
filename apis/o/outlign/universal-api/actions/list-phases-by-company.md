# Outlign: List Phases By Company

Retrieves project phase records from Outlign by company.

```
POST https://connect.mindcloud.co/v2/universal/apps/outlign/actions/list-phases-by-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Outlign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/outlign/actions/list-phases-by-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/outlign/actions/list-phases-by-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | yes | Filter phases by company ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client.id` | number |  |
| `client.title` | string |  |
| `company.id` | number |  |
| `company.title` | string |  |
| `createdAt` | string |  |
| `dueDate` | string |  |
| `id` | number |  |
| `isInternal` | boolean |  |
| `order` | number |  |
| `project.id` | number |  |
| `project.title` | string |  |
| `title` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Outlign API, this operation is `GET /phases` (base URL `https://go.outlign.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-phases-by-company.md) for the provider-specific parameters and requirements.

