# Jira Software Cloud: Get Create Metadata Issue Types For Project

Retrieves project issue types for Jira Software Cloud issue creation.

```
POST https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/get-create-metadata-issue-types-for-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jira Software Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/get-create-metadata-issue-types-for-project/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/get-create-metadata-issue-types-for-project/run', {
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
      "issueTypes": [
        {
          "description": "string",
          "hierarchyLevel": 1,
          "iconUrl": "https://example.com",
          "id": "string",
          "name": "Ava Chen",
          "scope": {
            "project": {
              "id": "string"
            }
          },
          "subtask": true
        }
      ],
      "maxResults": 1,
      "startAt": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `issueTypes[].description` | string |  |
| `issueTypes[].hierarchyLevel` | number |  |
| `issueTypes[].iconUrl` | string |  |
| `issueTypes[].id` | string |  |
| `issueTypes[].name` | string |  |
| `issueTypes[].scope.project.id` | string |  |
| `issueTypes[].subtask` | boolean |  |
| `maxResults` | number |  |
| `startAt` | number |  |
| `total` | number |  |

## Native endpoint

Through the native Jira Software Cloud API, this operation is `GET /ex/jira/:cloudId/rest/api/3/issue/createmeta/:projectIdOrKey/issuetypes` (base URL `https://api.atlassian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-create-metadata-issue-types-for-project.md) for the provider-specific parameters and requirements.

