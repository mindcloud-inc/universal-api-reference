# Intruder: List Issues



```
POST https://connect.mindcloud.co/v2/universal/apps/intruder/actions/list-issues/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Intruder `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intruder/actions/list-issues/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intruder/actions/list-issues/run', {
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
| `since` | string | no | Filter issues first detected on or after this timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cvssScore": 1,
      "description": "string",
      "exploitLikelihood": "string",
      "id": 1,
      "occurrences": "string",
      "remediation": "string",
      "severity": "string",
      "snoozed": true,
      "snoozeReason": "string",
      "snoozeUntil": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cvssScore` | number |  |
| `description` | string |  |
| `exploitLikelihood` | string |  |
| `id` | number |  |
| `occurrences` | string |  |
| `remediation` | string |  |
| `severity` | string |  |
| `snoozed` | boolean |  |
| `snoozeReason` | string |  |
| `snoozeUntil` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Intruder API, this operation is `GET /issues/` (base URL `https://api.intruder.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-issues.md) for the provider-specific parameters and requirements.

