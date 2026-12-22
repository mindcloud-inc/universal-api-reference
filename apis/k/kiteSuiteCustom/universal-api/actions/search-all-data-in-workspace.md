# Kite Suite: Search All Data in Workspace



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/search-all-data-in-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/search-all-data-in-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/search-all-data-in-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search query string. |
| `selectedtype` | string | no | Type of data to filter by (task, project, epic). |
| `projects[]` | array | no | Array of project IDs to filter by. |
| `assignees[]` | array | no | Array of assignee IDs to filter by. |
| `reporters[]` | array | no | Array of reporter IDs to filter by. |
| `status` | string | no | Status to filter by (done, open). |
| `priorities[]` | array | no | Array of priorities to filter by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "docs": [
        "string"
      ],
      "epics": [
        "string"
      ],
      "forms": [
        "string"
      ],
      "items": [
        "string"
      ],
      "whiteBoards": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `docs` | array |  |
| `epics` | array |  |
| `forms` | array |  |
| `items` | array |  |
| `whiteBoards` | array |  |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/workspace/search/:query` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-all-data-in-workspace.md) for the provider-specific parameters and requirements.

