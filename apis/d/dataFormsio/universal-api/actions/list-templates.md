# DataForms.io: List Templates

Retrieves templates from DataForms.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForms.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/list-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Filter templates by search term. |
| `limit` | number | no | Limit the number of templates returned. Maximum 50. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "acronym": "string",
          "confirmSubmit": true,
          "createdAt": "string",
          "description": "string",
          "id": "string",
          "layout": "string",
          "name": "Ava Chen",
          "redirectUrl": "https://example.com",
          "showHeader": true,
          "updatedAt": "string"
        }
      ],
      "meta": {
        "currentPage": 1,
        "lastPage": 1,
        "perPage": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].acronym` | string |  |
| `data[].confirmSubmit` | boolean |  |
| `data[].createdAt` | string |  |
| `data[].description` | string |  |
| `data[].id` | string |  |
| `data[].layout` | string |  |
| `data[].name` | string |  |
| `data[].redirectUrl` | string |  |
| `data[].showHeader` | boolean |  |
| `data[].updatedAt` | string |  |
| `meta.currentPage` | number |  |
| `meta.lastPage` | number |  |
| `meta.perPage` | number |  |
| `meta.total` | number |  |

## Native endpoint

Through the native DataForms.io API, this operation is `GET /templates` (base URL `https://api.dataforms.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

