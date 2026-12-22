# Strale: List Solutions

Retrieves solutions from Strale.

```
POST https://connect.mindcloud.co/v2/universal/apps/strale/actions/list-solutions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Strale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strale/actions/list-solutions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/strale/actions/list-solutions/run', {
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
| `category` | string | no | Filter by solution category slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "description": "string",
      "freshnessLevel": "string",
      "geography": "string",
      "lastTestedAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "priceCents": 1,
      "quality": "string",
      "reliability": "string",
      "slug": "string",
      "sqs": 1,
      "sqsLabel": "string",
      "stepCount": 1,
      "strategy": "string",
      "transparencyTag": "string",
      "trend": "string",
      "usable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Solution category. |
| `description` | string | Solution description. |
| `freshnessLevel` | string | Freshness indicator. |
| `geography` | string | Geography scope. |
| `lastTestedAt` | date | Most recent test timestamp. |
| `name` | string | Solution name. |
| `priceCents` | number | Solution price in cents. |
| `quality` | string | Quality grade. |
| `reliability` | string | Reliability grade. |
| `slug` | string | Solution slug. |
| `sqs` | number | Strale quality score. |
| `sqsLabel` | string | Human-readable quality label. |
| `stepCount` | number | Number of steps in the solution. |
| `strategy` | string | Execution strategy. |
| `transparencyTag` | string | Transparency classification. |
| `trend` | string | Current trend label. |
| `usable` | boolean | Whether the solution is currently usable. |

## Native endpoint

Through the native Strale API, this operation is `GET /v1/solutions` (base URL `https://api.strale.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-solutions.md) for the provider-specific parameters and requirements.

