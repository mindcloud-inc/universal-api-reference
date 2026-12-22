# ProProfs Project: Create Event

Creates a new event in ProProfs Project.

```
POST https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/create-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProProfs Project `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/create-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dueDate": "string",
    "eventName": "Ava Chen",
    "startDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/create-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dueDate": "string",
      "eventName": "Ava Chen",
      "startDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dueDate` | string | yes | The event due date in yyyymmdd format. |
| `eventName` | string | yes | The event name. |
| `projectId` | string | no | Attach the event to a project. |
| `startDate` | string | yes | The event start date in yyyymmdd format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateCreated": "string",
      "dateModified": "string",
      "dueDate": "string",
      "eventId": "string",
      "eventName": "Ava Chen",
      "projectId": "string",
      "startDate": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateCreated` | string |  |
| `dateModified` | string |  |
| `dueDate` | string |  |
| `eventId` | string |  |
| `eventName` | string |  |
| `projectId` | string |  |
| `startDate` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native ProProfs Project API, this operation is `POST /events` (base URL `https://api.projectbubble.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-event.md) for the provider-specific parameters and requirements.

