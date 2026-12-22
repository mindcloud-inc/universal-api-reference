# RunSignup: Manage Race Group and Team Types



```
POST https://connect.mindcloud.co/v2/universal/apps/runSignup/actions/manage-race-group-and-team-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RunSignup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runSignup/actions/manage-race-group-and-team-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "raceId": "string",
    "raceEventDaysId": 1,
    "request": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runSignup/actions/manage-race-group-and-team-types/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "raceId": "string",
      "raceEventDaysId": 1,
      "request": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `raceId` | string | yes | Path parameter: race_id |
| `raceEventDaysId` | number | yes | Race event days ID. This ID groups together events, typically by year. This ID is returned with the event information in the APIs to get races or a single race. |
| `request` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native RunSignup API returns.

## Native endpoint

Through the native RunSignup API, this operation is `POST /race/:race_id/teams/team-types` (base URL `https://api.runsignup.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/manage-race-group-and-team-types.md) for the provider-specific parameters and requirements.

