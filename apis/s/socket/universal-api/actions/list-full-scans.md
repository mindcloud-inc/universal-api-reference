# Socket: List Full Scans

Retrieves organization full scans from Socket.

```
POST https://connect.mindcloud.co/v2/universal/apps/socket/actions/list-full-scans/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/list-full-scans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socket/actions/list-full-scans/run', {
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
| `branch` | string | no |  |
| `commitHash` | string | no |  |
| `direction` | string | no |  |
| `from` | date | no |  |
| `page` | number | no |  |
| `perPage` | number | no |  |
| `pullRequest` | number | no |  |
| `repo` | string | no |  |
| `sort` | string | no |  |
| `useCursor` | boolean | no |  |
| `workspace` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextPage": 1,
      "nextPageCursor": "string",
      "results": [
        {
          "apiUrl": "https://example.com",
          "branch": "string",
          "commitHash": "string",
          "commitMessage": "string",
          "committers": [
            "string"
          ],
          "createdAt": "string",
          "htmlReportUrl": "https://example.com",
          "htmlUrl": "https://example.com",
          "id": "string",
          "integrationBranchUrl": "https://example.com",
          "integrationCommitUrl": "https://example.com",
          "integrationPullRequestUrl": "https://example.com",
          "integrationRepoUrl": "https://example.com",
          "integrationType": "string",
          "organizationId": "string",
          "organizationSlug": "string",
          "pullRequest": 1,
          "repo": "string",
          "repositoryId": "string",
          "repositorySlug": "string",
          "scanState": "string",
          "scanType": "string",
          "updatedAt": "string",
          "workspace": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextPage` | number |  |
| `nextPageCursor` | string |  |
| `results` | array<object> |  |
| `results[]` | object |  |
| `results[].apiUrl` | string |  |
| `results[].branch` | string |  |
| `results[].commitHash` | string |  |
| `results[].commitMessage` | string |  |
| `results[].committers` | array<string> |  |
| `results[].createdAt` | string |  |
| `results[].htmlReportUrl` | string |  |
| `results[].htmlUrl` | string |  |
| `results[].id` | string |  |
| `results[].integrationBranchUrl` | string |  |
| `results[].integrationCommitUrl` | string |  |
| `results[].integrationPullRequestUrl` | string |  |
| `results[].integrationRepoUrl` | string |  |
| `results[].integrationType` | string |  |
| `results[].organizationId` | string |  |
| `results[].organizationSlug` | string |  |
| `results[].pullRequest` | number |  |
| `results[].repo` | string |  |
| `results[].repositoryId` | string |  |
| `results[].repositorySlug` | string |  |
| `results[].scanState` | string | The current processing status of the SBOM |
| `results[].scanType` | string |  |
| `results[].updatedAt` | string |  |
| `results[].workspace` | string |  |

## Native endpoint

Through the native Socket API, this operation is `GET /orgs/:org_slug/full-scans` (base URL `https://api.socket.dev/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-full-scans.md) for the provider-specific parameters and requirements.

