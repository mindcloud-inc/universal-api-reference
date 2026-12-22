# GoTeamup: Get Membership Allotment

Retrieves membership allotment details from GoTeamup.

```
POST https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/get-membership-allotment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoTeamup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/get-membership-allotment/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/get-membership-allotment/run', {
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
| `id` | number | yes | The TeamUp membership ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ignoreNoShows": true,
      "periodLimits": [
        {
          "maxUses": 1,
          "period": "string",
          "type": "string"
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
| `ignoreNoShows` | boolean |  |
| `periodLimits[].maxUses` | number |  |
| `periodLimits[].period` | string |  |
| `periodLimits[].type` | string |  |

## Native endpoint

Through the native GoTeamup API, this operation is `GET /memberships/:id/allotment` (base URL `https://goteamup.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-membership-allotment.md) for the provider-specific parameters and requirements.

