# Deputy: Get Leave Request

Retrieves a single leave request from Deputy.

```
POST https://connect.mindcloud.co/v2/universal/apps/deputy/actions/get-leave-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deputy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deputy/actions/get-leave-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deputy/actions/get-leave-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Leave request ID from Deputy. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_DPMetaData": {},
      "AllDay": true,
      "Comment": "string",
      "Company": 1,
      "Created": "2026-05-07T12:00:00.000Z",
      "DateEnd": "2026-05-07T12:00:00.000Z",
      "DateStart": "2026-05-07T12:00:00.000Z",
      "Employee": 1,
      "EmployeeName": "Ava Chen",
      "End": 1,
      "EndTimeLocalized": "2026-05-07T12:00:00.000Z",
      "Id": 1,
      "LeaveRule": 1,
      "Modified": "2026-05-07T12:00:00.000Z",
      "Start": 1,
      "StartTimeLocalized": "2026-05-07T12:00:00.000Z",
      "Status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_DPMetaData` | object |  |
| `AllDay` | boolean |  |
| `Comment` | string |  |
| `Company` | number |  |
| `Created` | date |  |
| `DateEnd` | date |  |
| `DateStart` | date |  |
| `Employee` | number |  |
| `EmployeeName` | string |  |
| `End` | number |  |
| `EndTimeLocalized` | date |  |
| `Id` | number |  |
| `LeaveRule` | number |  |
| `Modified` | date |  |
| `Start` | number |  |
| `StartTimeLocalized` | date |  |
| `Status` | number |  |

## Native endpoint

Through the native Deputy API, this operation is `GET /api/v1/resource/Leave/:id` (base URL `https://{{credentials.endpoint}}.deputy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-leave-request.md) for the provider-specific parameters and requirements.

