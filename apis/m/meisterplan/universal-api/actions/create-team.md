# Meisterplan: Create Team

Creates a new team in Meisterplan.

```
POST https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/create-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Meisterplan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/create-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/create-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resourceKey` | string | no |  |
| `name` | string | yes |  |
| `primaryRole` | object | no |  |
| `obsUnits` | object | no |  |
| `skills[]` | array<string> | no |  |
| `resourceManager` | object | no |  |
| `costPerHour` | number | no |  |
| `costPerHourValidFrom` | date | no |  |
| `costRates[]` | array<object> | no |  |
| `standardBillingRatePerHour` | number | no |  |
| `velocity` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "costPerHour": 1,
      "id": "string",
      "name": "Ava Chen",
      "period": {
        "finish": "2026-05-07T12:00:00.000Z",
        "start": "2026-05-07T12:00:00.000Z"
      },
      "resourceKey": "string",
      "standardBillingRatePerHour": 1,
      "status": "string",
      "velocity": {
        "storyPointsPerPersonDay": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `costPerHour` | number | Cost per hour |
| `id` | string | Team ID |
| `name` | string | Team name |
| `period.finish` | date | Period finish |
| `period.start` | date | Period start |
| `resourceKey` | string | Resource key |
| `standardBillingRatePerHour` | number | Standard billing rate per hour |
| `status` | string | Team status |
| `velocity.storyPointsPerPersonDay` | number | Story points per person day |

## Native endpoint

Through the native Meisterplan API, this operation is `POST /teams` (base URL `https://api.us.meisterplan.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-team.md) for the provider-specific parameters and requirements.

