# Aspire: Create Clock Time



```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/create-clock-time/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/create-clock-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactID": "string",
    "clockStartDateTime": "2026-05-07T12:00:00.000Z",
    "clockEndDateTime": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/create-clock-time/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactID": "string",
      "clockStartDateTime": "2026-05-07T12:00:00.000Z",
      "clockEndDateTime": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactID` | list | yes |  |
| `clockStartDateTime` | date | yes |  |
| `clockEndDateTime` | date | yes |  |
| `RouteID` | list | no | Either Route ID or Crew Leader Contact ID field is required |
| `crewLeaderContactID` | list | no | Either Route ID or Crew Leader Contact ID field is required |
| `BreakTime` | number | no |  |
| `ClockStartLat` | number | no |  |
| `ClockStartLong` | number | no |  |
| `ClockEndLat` | number | no |  |
| `ClockEndLong` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | number |  |

## Native endpoint

Through the native Aspire API, this operation is `POST ClockTimes` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-clock-time.md) for the provider-specific parameters and requirements.

