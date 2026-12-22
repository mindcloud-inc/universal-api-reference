# Algolia: Retrieve Log Entries

Retrieves log entries from the Algolia application.

```
POST https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-log-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Algolia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-log-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-log-entries/run', {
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
| `length` | number | no | Maximum number of log entries to retrieve. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `offset` | number | no | Position of the first log entry to retrieve. |
| `type` | string | no | Log entry type to filter by. |
| `indexName` | string | no | Index name to filter logs by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "logs": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `logs` | array<object> |  |

## Native endpoint

Through the native Algolia API, this operation is `GET /1/logs` (base URL `https://{{credentials.applicationId}}.algolia.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-log-entries.md) for the provider-specific parameters and requirements.

