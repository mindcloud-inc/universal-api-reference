# Netlify: List Site Deploys



```
POST https://connect.mindcloud.co/v2/universal/apps/netlify/actions/list-site-deploys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Netlify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netlify/actions/list-site-deploys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netlify/actions/list-site-deploys/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": "string"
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
| `siteId` | list<string> | yes |  |
| `deployPreviews` | boolean | no |  |
| `production` | boolean | no |  |
| `state` | list<string> | no | One of: `accepted`, `building`, `enqueued`, `error`, `new`, `pending_review`, `prepared`, `preparing`, `processed`, `processing`, `ready`, `rejected`, `retrying`, `uploaded`, `uploading`. |
| `branch` | string | no | Example: `main`. |
| `latestPublished` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adminUrl": "https://example.com",
      "agentRunnerId": "string",
      "availableFunctions": [
        {}
      ],
      "blobsRegion": "string",
      "branch": "string",
      "buildId": "string",
      "commitMessage": "string",
      "commitRef": "string",
      "committer": {},
      "commitUrl": "https://example.com",
      "context": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deploySslUrl": "https://example.com",
      "deployTime": 1,
      "deployUrl": "https://example.com",
      "deployValidationsReport": {},
      "edgeFunctionsPresent": true,
      "entryPath": "string",
      "errorMessage": "string",
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "framework": "string",
      "functionSchedules": [
        {}
      ],
      "id": "string",
      "lighthouse": {},
      "lighthousePluginScores": {},
      "links": {},
      "locked": true,
      "manualDeploy": true,
      "name": "Ava Chen",
      "pendingReviewReason": "string",
      "pluginState": "string",
      "publicRepo": true,
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "required": [
        "string"
      ],
      "requiredFunctions": [
        "string"
      ],
      "reviewId": "string",
      "reviewUrl": "https://example.com",
      "screenshotUrl": "https://example.com",
      "siteId": "string",
      "skewProtectionToken": "string",
      "skipped": true,
      "skippedLog": {},
      "sslUrl": "https://example.com",
      "state": "string",
      "strictContributorVerificationFailure": true,
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "userId": "string",
      "viewsCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adminUrl` | string |  |
| `agentRunnerId` | string |  |
| `availableFunctions` | array<object> |  |
| `blobsRegion` | string |  |
| `branch` | string |  |
| `buildId` | string |  |
| `commitMessage` | string |  |
| `commitRef` | string |  |
| `committer` | object |  |
| `commitUrl` | string |  |
| `context` | string |  |
| `createdAt` | date |  |
| `deploySslUrl` | string |  |
| `deployTime` | number |  |
| `deployUrl` | string |  |
| `deployValidationsReport` | object |  |
| `edgeFunctionsPresent` | boolean |  |
| `entryPath` | string |  |
| `errorMessage` | string |  |
| `expiresAt` | date |  |
| `framework` | string |  |
| `functionSchedules` | array<object> |  |
| `id` | string |  |
| `lighthouse` | object |  |
| `lighthousePluginScores` | object |  |
| `links` | object |  |
| `locked` | boolean |  |
| `manualDeploy` | boolean |  |
| `name` | string |  |
| `pendingReviewReason` | string |  |
| `pluginState` | string |  |
| `publicRepo` | boolean |  |
| `publishedAt` | date |  |
| `required` | array<string> |  |
| `requiredFunctions` | array<string> |  |
| `reviewId` | string |  |
| `reviewUrl` | string |  |
| `screenshotUrl` | string |  |
| `siteId` | string |  |
| `skewProtectionToken` | string |  |
| `skipped` | boolean |  |
| `skippedLog` | object |  |
| `sslUrl` | string |  |
| `state` | string |  |
| `strictContributorVerificationFailure` | boolean |  |
| `title` | string |  |
| `updatedAt` | date |  |
| `url` | string |  |
| `userId` | string |  |
| `viewsCount` | number |  |

## Native endpoint

Through the native Netlify API, this operation is `GET /sites/:site_id/deploys` (base URL `https://api.netlify.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-site-deploys.md) for the provider-specific parameters and requirements.

