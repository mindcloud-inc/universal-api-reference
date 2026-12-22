# Channels: List Calls

Retrieves calls from Channels.

```
POST https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-calls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Channels `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-calls/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFrom` | string | no | Optional lower bound for calls. |
| `dateTo` | string | no | Optional upper bound for calls. |
| `direction` | string | no | Optional call direction filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "agentMsisdn": "string",
          "agentMsisdnIsoCountry": "string",
          "agentMsisdnLabel": "string",
          "agentName": "Ava Chen",
          "agentSurname": "Ava Chen",
          "agentUsername": "Ava Chen",
          "answered": true,
          "answeredDate": "2026-05-07T12:00:00.000Z",
          "appType": "string",
          "contactName": "Ava Chen",
          "contactSurname": "Ava Chen",
          "direction": "string",
          "finishDate": "2026-05-07T12:00:00.000Z",
          "id": 1,
          "lengthSeconds": 1,
          "msisdn": "string",
          "recordEventType": "string",
          "recordId": 1,
          "recordingExists": true,
          "startDate": "2026-05-07T12:00:00.000Z"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].agentMsisdn` | string |  |
| `[].agentMsisdnIsoCountry` | string |  |
| `[].agentMsisdnLabel` | string |  |
| `[].agentName` | string |  |
| `[].agentSurname` | string |  |
| `[].agentUsername` | string |  |
| `[].answered` | boolean |  |
| `[].answeredDate` | date |  |
| `[].appType` | string |  |
| `[].contactName` | string |  |
| `[].contactSurname` | string |  |
| `[].direction` | string |  |
| `[].finishDate` | date |  |
| `[].id` | number |  |
| `[].lengthSeconds` | number |  |
| `[].msisdn` | string |  |
| `[].recordEventType` | string |  |
| `[].recordId` | number |  |
| `[].recordingExists` | boolean |  |
| `[].startDate` | date |  |

## Native endpoint

Through the native Channels API, this operation is `GET /api/v1/calls` (base URL `https://api.channels.app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-calls.md) for the provider-specific parameters and requirements.

