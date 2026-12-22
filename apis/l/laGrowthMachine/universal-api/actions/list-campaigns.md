# LaGrowthMachine: List Campaigns

Retrieves campaigns from LaGrowthMachine.

```
POST https://connect.mindcloud.co/v2/universal/apps/laGrowthMachine/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaGrowthMachine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laGrowthMachine/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "limit": "25",
    "skip": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/laGrowthMachine/actions/list-campaigns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "limit": "25",
      "skip": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | yes | Maximum number of campaigns to return. Default: `25`. |
| `skip` | number | yes | Number of records to skip for pagination. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "description": "string",
      "id": "string",
      "language": "string",
      "launchedAt": 1,
      "leadsCount": 1,
      "modifiedAt": 1,
      "name": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number | Campaign creation timestamp. |
| `description` | string | Campaign description. |
| `id` | string | Campaign identifier. |
| `language` | string | Campaign language. |
| `launchedAt` | number | Campaign launch timestamp. |
| `leadsCount` | number | Number of leads in the campaign. |
| `modifiedAt` | number | Campaign last update timestamp. |
| `name` | string | Campaign name. |
| `status` | string | Campaign status. |

## Native endpoint

Through the native LaGrowthMachine API, this operation is `GET /campaigns` (base URL `https://apiv2.lagrowthmachine.com/flow`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

