# Anthropic: Get Messages Usage Report

Retrieves the Anthropic messages usage report.

```
POST https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/get-messages-usage-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anthropic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/get-messages-usage-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startingAt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anthropic/actions/get-messages-usage-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startingAt": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startingAt` | string | yes | Start timestamp (inclusive) for the report window. |
| `endingAt` | string | no | End timestamp (exclusive) for the report window. |
| `bucketWidth` | string | no | Aggregation bucket width. |
| `groupBy` | list<string> | no | Dimensions used to group usage metrics. |
| `workspaceIds` | list<string> | no | Filter by workspace IDs. |
| `apiKeyIds` | list<string> | no | Filter by API key IDs. |
| `model` | string | no | Filter by model name. |
| `limit` | number | no | Number of rows per page. |
| `page` | number | no | Page number for pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "hasMore": true,
      "nextPage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Usage report rows. |
| `hasMore` | boolean | Whether more report pages are available. |
| `nextPage` | string | Opaque token for the next page. |

## Native endpoint

Through the native Anthropic API, this operation is `GET /v1/organizations/usage_report/messages` (base URL `https://api.anthropic.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-messages-usage-report.md) for the provider-specific parameters and requirements.

