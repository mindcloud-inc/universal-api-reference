# GoTeamup: List Customer Forms

Finds customer forms in GoTeamup.

```
POST https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/list-customer-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoTeamup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/list-customer-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/list-customer-forms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "next": {},
      "previous": {},
      "results": [
        {
          "createdAt": "string",
          "fields": "string",
          "forceStaleUpdates": true,
          "id": 1,
          "memberships": "string",
          "membershipsAppliesTo": "string",
          "name": "Ava Chen",
          "offeringTypes": "string",
          "offeringTypesAppliesTo": "string",
          "order": 1,
          "submissionsExpireAfter": {}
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
| `count` | number |  |
| `next` | object |  |
| `previous` | object |  |
| `results[].createdAt` | string |  |
| `results[].fields` | string |  |
| `results[].forceStaleUpdates` | boolean |  |
| `results[].id` | number |  |
| `results[].memberships` | string |  |
| `results[].membershipsAppliesTo` | string |  |
| `results[].name` | string |  |
| `results[].offeringTypes` | string |  |
| `results[].offeringTypesAppliesTo` | string |  |
| `results[].order` | number |  |
| `results[].submissionsExpireAfter` | object |  |

## Native endpoint

Through the native GoTeamup API, this operation is `GET /customer_forms` (base URL `https://goteamup.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customer-forms.md) for the provider-specific parameters and requirements.

