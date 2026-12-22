# SmartSuite: List Deleted Records

Retrieves deleted records from SmartSuite.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSuite/actions/list-deleted-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartSuite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSuite/actions/list-deleted-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "solutionId": "69b45da87cb40fc74dbb4b83"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSuite/actions/list-deleted-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "solutionId": "69b45da87cb40fc74dbb4b83"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `solutionId` | string | yes | The SmartSuite solution ID whose deleted records should be listed. Example: `69b45da87cb40fc74dbb4b83`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicationId": "string",
      "applicationName": "Ava Chen",
      "applicationRecordTerm": "string",
      "applicationSlug": "string",
      "deletedBy": "string",
      "deletedDate": {
        "date": "string",
        "includeTime": true
      },
      "id": "string",
      "lastUpdated": {
        "by": "string",
        "on": "string"
      },
      "solutionId": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicationId` | string |  |
| `applicationName` | string |  |
| `applicationRecordTerm` | string |  |
| `applicationSlug` | string |  |
| `deletedBy` | string |  |
| `deletedDate.date` | string |  |
| `deletedDate.includeTime` | boolean |  |
| `id` | string |  |
| `lastUpdated.by` | string |  |
| `lastUpdated.on` | string |  |
| `solutionId` | string |  |
| `title` | string |  |

## Native endpoint

Through the native SmartSuite API, this operation is `POST /deleted-records/` (base URL `https://app.smartsuite.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deleted-records.md) for the provider-specific parameters and requirements.

