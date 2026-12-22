# TOPdesk: Get Incident Time Spent

Retrieves time spent for an incident from TOPdesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/tOPdesk/actions/get-incident-time-spent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TOPdesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tOPdesk/actions/get-incident-time-spent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tOPdesk/actions/get-incident-time-spent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Incident identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationDate": "2026-05-07T12:00:00.000Z",
      "entryDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "notes": "string",
      "status": 1,
      "timeSpent": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationDate` | date |  |
| `entryDate` | date |  |
| `id` | string |  |
| `notes` | string |  |
| `status` | number |  |
| `timeSpent` | number |  |

## Native endpoint

Through the native TOPdesk API, this operation is `GET /incidents/id/:id/timespent` (base URL `https://usatopdesktrial2.topdesk.net/tas/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-incident-time-spent.md) for the provider-specific parameters and requirements.

