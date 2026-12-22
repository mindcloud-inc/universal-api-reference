# Jira Software Cloud: Edit Issue

Updates an existing issue in Jira Software Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/edit-issue/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jira Software Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/edit-issue/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cloudId": "string",
    "issueIdOrKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/edit-issue/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cloudId": "string",
      "issueIdOrKey": "string"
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
| `fields` | object | no | Issue fields object to update. |
| `issueIdOrKey` | string | yes | Issue ID or key such as PROJ-123. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `returnIssue` | boolean | no | When true, Jira returns the updated issue in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expand": "string",
      "fields": {
        "summary": "string"
      },
      "id": "string",
      "key": "string",
      "self": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expand` | string |  |
| `fields.summary` | string |  |
| `id` | string |  |
| `key` | string |  |
| `self` | string |  |

## Native endpoint

Through the native Jira Software Cloud API, this operation is `PUT /ex/jira/:cloudId/rest/api/3/issue/:issueIdOrKey` (base URL `https://api.atlassian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/edit-issue.md) for the provider-specific parameters and requirements.

