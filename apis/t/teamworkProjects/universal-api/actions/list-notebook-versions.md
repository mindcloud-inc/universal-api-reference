# Teamwork Projects: List Notebook Versions

Retrieves notebook versions from Teamwork Projects.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamworkProjects/actions/list-notebook-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teamwork Projects `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamworkProjects/actions/list-notebook-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "notebookId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamworkProjects/actions/list-notebook-versions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "notebookId": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `notebookId` | number | yes | Teamwork notebook ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "included": {},
      "versions": [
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
| `included` | object | Included related resources keyed by type. |
| `versions` | array<object> | Notebook version records for the selected notebook. |

## Native endpoint

Through the native Teamwork Projects API, this operation is `GET /notebooks/{{notebookId}}/versions.json` (base URL `{{credentials.accessTokenRequest.installation.apiEndPoint}}projects/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-notebook-versions.md) for the provider-specific parameters and requirements.

