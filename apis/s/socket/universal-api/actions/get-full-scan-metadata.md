# Socket: Get Full Scan Metadata

Retrieves full scan metadata from Socket.

```
POST https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-full-scan-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-full-scan-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fullScanId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-full-scan-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fullScanId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fullScanId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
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
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiUrl` | string |  |
| `branch` | string |  |
| `commitHash` | string |  |
| `commitMessage` | string |  |
| `committers` | array<string> |  |
| `createdAt` | string |  |
| `htmlReportUrl` | string |  |
| `htmlUrl` | string |  |
| `id` | string |  |
| `integrationBranchUrl` | string |  |
| `integrationCommitUrl` | string |  |
| `integrationPullRequestUrl` | string |  |
| `integrationRepoUrl` | string |  |
| `integrationType` | string |  |
| `organizationId` | string |  |
| `organizationSlug` | string |  |
| `pullRequest` | number |  |
| `repo` | string |  |
| `repositoryId` | string |  |
| `repositorySlug` | string |  |
| `scanState` | string | The current processing status of the SBOM |
| `scanType` | string |  |
| `updatedAt` | string |  |
| `workspace` | string |  |

## Native endpoint

Through the native Socket API, this operation is `GET /orgs/:org_slug/full-scans/:full_scan_id/metadata` (base URL `https://api.socket.dev/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-full-scan-metadata.md) for the provider-specific parameters and requirements.

