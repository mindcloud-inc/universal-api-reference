# Hey Reach: Add Leads To List

Adds leads to a list in Hey Reach.

```
POST https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/add-leads-to-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hey Reach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/add-leads-to-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leads[]": [
      {}
    ],
    "listId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/add-leads-to-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leads[]": [{}],
      "listId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leads[]` | array<object> | yes |  |
| `listId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedLeadsCount": 1,
      "failedLeadsCount": 1,
      "updatedLeadsCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedLeadsCount` | number |  |
| `failedLeadsCount` | number |  |
| `updatedLeadsCount` | number |  |

## Native endpoint

Through the native Hey Reach API, this operation is `POST /api/public/list/AddLeadsToListV2` (base URL `https://api.heyreach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-leads-to-list.md) for the provider-specific parameters and requirements.

