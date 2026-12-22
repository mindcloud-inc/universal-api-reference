# Jitbit Helpdesk: Get Ticket Integration Data



```
POST https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/get-ticket-integration-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jitbit Helpdesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/get-ticket-integration-data/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/get-ticket-integration-data/run', {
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
| `id` | number | yes | Jitbit ticket ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asanaTaskUrl": "https://example.com",
      "basecampTodoUrl": "https://example.com",
      "bitbucketIssueUrl": "https://example.com",
      "gitHubIssueUrl": "https://example.com",
      "gitLabIssueUrl": "https://example.com",
      "harvestProjectUrl": "https://example.com",
      "jiraIssueUrl": "https://example.com",
      "trelloCardUrl": "https://example.com",
      "vsoWorkItemUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asanaTaskUrl` | string | Linked Asana task URL. |
| `basecampTodoUrl` | string | Linked Basecamp todo URL. |
| `bitbucketIssueUrl` | string | Linked Bitbucket issue URL. |
| `gitHubIssueUrl` | string | Linked GitHub issue URL. |
| `gitLabIssueUrl` | string | Linked GitLab issue URL. |
| `harvestProjectUrl` | string | Linked Harvest project URL. |
| `jiraIssueUrl` | string | Linked Jira issue URL. |
| `trelloCardUrl` | string | Linked Trello card URL. |
| `vsoWorkItemUrl` | string | Linked Azure DevOps work item URL. |

## Native endpoint

Through the native Jitbit Helpdesk API, this operation is `GET /TicketIntegrationData` (base URL `{{credentials.helpdeskBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket-integration-data.md) for the provider-specific parameters and requirements.

