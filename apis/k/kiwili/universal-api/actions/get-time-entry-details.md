# Kiwili: Get Time Entry Details

Retrieves details for a time entry in Kiwili.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-time-entry-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwili `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-time-entry-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "time_entry_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-time-entry-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "time_entry_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `time_entry_id` | number | yes | The Kiwili time entry ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Description": "string",
      "EntryDate": "string",
      "Hours": 1,
      "Id": 1,
      "ProjectId": 1,
      "TaskId": 1,
      "UserId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Description` | string |  |
| `EntryDate` | string |  |
| `Hours` | number |  |
| `Id` | number |  |
| `ProjectId` | number |  |
| `TaskId` | number |  |
| `UserId` | number |  |

## Native endpoint

Through the native Kiwili API, this operation is `GET /timeentry/:time_entry_id` (base URL `https://mindcloud.kiwili.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-time-entry-details.md) for the provider-specific parameters and requirements.

