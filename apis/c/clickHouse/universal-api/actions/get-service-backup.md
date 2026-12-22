# ClickHouse: Get Service Backup



```
POST https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-service-backup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickHouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-service-backup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string",
    "serviceId": "string",
    "backupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-service-backup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string",
      "serviceId": "string",
      "backupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | ID of the organization that owns the service. |
| `serviceId` | string | yes | ID of the requested service. |
| `backupId` | string | yes | ID of the requested backup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "backupName": "Ava Chen",
      "bucket": {},
      "durationInSeconds": 1,
      "finishedAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "serviceId": "string",
      "sizeInBytes": 1,
      "startedAt": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backupName` | string | Backup name on the external backup bucket. |
| `bucket` | object | Backup bucket where the backup is stored. |
| `durationInSeconds` | number | Backup duration in seconds. |
| `finishedAt` | date | Backup finish timestamp. |
| `id` | string | Unique backup ID. |
| `serviceId` | string | Service ID associated with the backup. |
| `sizeInBytes` | number | Backup size in bytes. |
| `startedAt` | date | Backup start timestamp. |
| `status` | string | Backup status. |
| `type` | string | Backup type. |

## Native endpoint

Through the native ClickHouse API, this operation is `GET /v1/organizations/[:organizationId]/services/[:serviceId]/backups/[:backupId]` (base URL `https://api.clickhouse.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-service-backup.md) for the provider-specific parameters and requirements.

