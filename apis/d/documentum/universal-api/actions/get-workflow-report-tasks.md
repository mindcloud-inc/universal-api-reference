# Documentum: Get Workflow Report Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-workflow-report-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documentum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-workflow-report-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "repositoryName": "d2repo",
    "workflowId": "4d00000180001234"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-workflow-report-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "repositoryName": "d2repo",
      "workflowId": "4d00000180001234"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `repositoryName` | string | yes | Documentum repository name. Example: `d2repo`. |
| `workflowId` | string | yes | Workflow ID whose report tasks should be returned. Example: `4d00000180001234`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterName` | string | no | Optional D2-Config workflow filter name. Example: `Open Tasks`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entries": [
        {
          "id": "string",
          "links": [
            {
              "href": "https://example.com",
              "rel": "https://example.com"
            }
          ],
          "status": "string",
          "title": "string"
        }
      ],
      "id": "string",
      "title": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entries[].id` | string | Report task identifier. |
| `entries[].links[].href` | string | Report task link URL. |
| `entries[].links[].rel` | string | Report task link relation. |
| `entries[].status` | string | Report task status. |
| `entries[].title` | string | Report task title. |
| `id` | string | Workflow report feed identifier. |
| `title` | string | Workflow report title. |
| `updated` | date | Last update timestamp. |

## Native endpoint

Through the native Documentum API, this operation is `GET /repositories/{repositoryName}/d2-workflows/{workflowId}/d2-report-tasks` (base URL `{{credentials.documentumRestBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow-report-tasks.md) for the provider-specific parameters and requirements.

