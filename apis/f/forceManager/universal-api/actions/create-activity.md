# ForceManager: Create Activity

Creates a new activity in ForceManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/create-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ForceManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/create-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityDateTime": "2026-05-07T12:00:00.000Z",
    "salesRepId": 1,
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/create-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityDateTime": "2026-05-07T12:00:00.000Z",
      "salesRepId": 1,
      "accountId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activityDateTime` | date | yes | Date and time of the activity. |
| `salesRepId` | number | yes | ID of the sales rep user this activity is created for. |
| `accountId` | number | yes | ID of the account this activity is assigned to. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "activityDateTime": "2026-05-07T12:00:00.000Z",
      "comment": "string",
      "contactId": 1,
      "id": 1,
      "isCheckin": true,
      "salesRepId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number | ID of the account this activity is assigned to. |
| `activityDateTime` | date | Date and time of the activity. |
| `comment` | string | Comments for the activity. |
| `contactId` | number | ID of the contact this activity is assigned to. |
| `id` | number | Unique identifier for the activity. |
| `isCheckin` | boolean | Whether this is a check-in activity. |
| `salesRepId` | number | ID of the sales rep user this activity has been created for. |

## Native endpoint

Through the native ForceManager API, this operation is `POST /activities`. The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-activity.md) for the provider-specific parameters and requirements.

