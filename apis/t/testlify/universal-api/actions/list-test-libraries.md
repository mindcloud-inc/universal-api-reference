# Testlify: List Test Libraries

Retrieves Testlify test libraries with optional filters and pagination.

```
POST https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-test-libraries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testlify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-test-libraries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-test-libraries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `query` | string | no | Search query string. |
| `type` | string | no | Test library type. |
| `difficulty` | string | no | Test difficulty. |
| `jobRoleId` | string | no | Job role identifier. |
| `isCompanyTest` | boolean | no | Include company tests. |
| `isTestlifyLibraries` | boolean | no | Include Testlify libraries. |
| `language` | string | no | Library language. |
| `isAssessment` | boolean | no | Include assessment-ready libraries. |
| `archived` | boolean | no | Include archived libraries. |
| `industryType` | string | no | Industry type filter. |
| `template` | boolean | no | Filter template libraries. |
| `isAiInterview` | boolean | no | Filter AI interview libraries. |
| `limit` | number | no | Number of items to return. |
| `skip` | number | no | Number of items to skip. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Testlify API returns.

## Native endpoint

Through the native Testlify API, this operation is `GET /v1/test/library/search` (base URL `https://api.testlify.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-test-libraries.md) for the provider-specific parameters and requirements.

