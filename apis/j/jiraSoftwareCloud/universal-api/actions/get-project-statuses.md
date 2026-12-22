# Jira Software Cloud: Get Project Statuses

Retrieves project statuses from Jira Software Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/get-project-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jira Software Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/get-project-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cloudId": "string",
    "projectIdOrKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/get-project-statuses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cloudId": "string",
      "projectIdOrKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cloudId` | string | yes | Jira cloud site ID returned by Accessible Resources. |
| `projectIdOrKey` | string | yes | Project ID or key such as ENG. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "statuses": [
        {
          "description": "string",
          "iconUrl": "https://example.com",
          "id": "string",
          "name": "Ava Chen",
          "scope": {
            "project": {
              "id": "string"
            }
          },
          "statusCategory": {
            "key": "string"
          }
        }
      ],
      "subtask": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `name` | string |  |
| `statuses[].description` | string |  |
| `statuses[].iconUrl` | string |  |
| `statuses[].id` | string |  |
| `statuses[].name` | string |  |
| `statuses[].scope.project.id` | string |  |
| `statuses[].statusCategory.key` | string |  |
| `subtask` | boolean |  |

## Native endpoint

Through the native Jira Software Cloud API, this operation is `GET /ex/jira/:cloudId/rest/api/3/project/:projectIdOrKey/statuses` (base URL `https://api.atlassian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-statuses.md) for the provider-specific parameters and requirements.

