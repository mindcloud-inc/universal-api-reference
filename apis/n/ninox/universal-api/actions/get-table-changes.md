# Ninox: Get Table Changes

Retrieves table changes from Ninox by sequence number.

```
POST https://connect.mindcloud.co/v2/universal/apps/ninox/actions/get-table-changes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ninox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninox/actions/get-table-changes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "team_id",
    "dbId": "database_id",
    "tableId": "A",
    "sinceSq": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ninox/actions/get-table-changes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "team_id",
      "dbId": "database_id",
      "tableId": "A",
      "sinceSq": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | The team ID that owns the target database. Example: `team_id`. |
| `dbId` | string | yes | The Ninox database ID. Example: `database_id`. |
| `tableId` | string | yes | The Ninox table ID. Example: `A`. |
| `sinceSq` | number | yes | Return changes since this sequence number. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "files": [
        {}
      ],
      "nextRid": 1,
      "removes": [
        {}
      ],
      "reports": {},
      "seq": 1,
      "updates": {},
      "views": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `files` | array<object> | File changes since the sequence number. |
| `nextRid` | number | Next record ID for the table. |
| `removes` | array<object> | Removed records since the sequence number. |
| `reports` | object | Report changes keyed by report identifier. |
| `seq` | number | Latest sequence number in the change set. |
| `updates` | object | Updated records keyed by Ninox record identifier. |
| `views` | object | View changes keyed by view identifier. |

## Native endpoint

Through the native Ninox API, this operation is `GET teams/:teamId/databases/:dbId/tables/:tableId/changes` (base URL `https://api.ninox.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-table-changes.md) for the provider-specific parameters and requirements.

