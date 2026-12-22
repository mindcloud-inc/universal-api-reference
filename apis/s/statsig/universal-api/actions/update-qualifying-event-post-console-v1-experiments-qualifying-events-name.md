# Statsig: Update Qualifying Event

Updates a qualifying event in Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/update-qualifying-event-post-console-v1-experiments-qualifying-events-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/update-qualifying-event-post-console-v1-experiments-qualifying-events-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "sql": "string",
    "timestampColumn": "string",
    "idTypeMapping": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/update-qualifying-event-post-console-v1-experiments-qualifying-events-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "sql": "string",
      "timestampColumn": "string",
      "idTypeMapping": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | name |
| `description` | string | no | Request body field. |
| `tags` | list | no | Request body field. |
| `sql` | string | yes | Request body field. |
| `timestampColumn` | string | yes | Request body field. |
| `timestampAsDay` | boolean | no | Request body field. |
| `idTypeMapping` | list | yes | Request body field. |
| `sourceType` | string | no | Request body field. |
| `tableName` | string | no | Request body field. |
| `datePartitionColumn` | string | no | Request body field. |
| `customFieldMapping` | list | no | Request body field. |
| `isReadOnly` | boolean | no | Request body field. |
| `isVerified` | boolean | no | Request body field. |
| `disableCURE` | boolean | no | Request body field. |
| `owner` | object | no | Request body field. |
| `team` | string | no | Request body field. |
| `teamID` | string | no | Request body field. |
| `dryRun` | boolean | no | Request body field. |
| `skipValidation` | boolean | no | Request body field. |
| `allColumns` | list | no | Request body field. |
| `columnTypes` | list | no | Request body field. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `POST /console/v1/experiments/qualifying_events/{name}` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-qualifying-event-post-console-v1-experiments-qualifying-events-name.md) for the provider-specific parameters and requirements.

