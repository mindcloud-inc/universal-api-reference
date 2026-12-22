# PDF-API.io: List Templates

Retrieves a list of templates from PDF-API.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFAPIio/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF-API.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFAPIio/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFAPIio/actions/list-templates/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "meta": {},
      "name": "Ava Chen",
      "teamId": 1,
      "teamName": "Ava Chen",
      "type": "string",
      "variables": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | The creation date of the template. |
| `id` | number | The unique identifier of the template. |
| `meta` | object | Additional metadata associated with the template. |
| `name` | string | The name of the template. |
| `teamId` | number | The unique identifier of the team that owns the template. |
| `teamName` | string | The name of the team that owns the template. |
| `type` | string | The type of the template, such as editor or html. |
| `variables` | array<object> | The variables defined for the template. |

## Native endpoint

Through the native PDF-API.io API, this operation is `GET /templates` (base URL `https://pdf-api.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

