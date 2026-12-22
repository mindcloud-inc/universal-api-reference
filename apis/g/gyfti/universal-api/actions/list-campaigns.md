# gyfti: List Campaigns

Retrieves campaigns from gyfti.

```
POST https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a gyfti `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/list-campaigns/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/list-campaigns/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `constraints` | string | no | Optional URL-safe JSON array of Bubble search constraints, such as [{"key":"Campaign Type","constraint_type":"equals","value":"Trigger"}]. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Campaign Active Status": "string",
      "Campaign Status": "string",
      "Campaign Type": "string",
      "Campaign_Name": "Ava Chen",
      "Company owner": "string",
      "Cost": 1,
      "id": "string",
      "Owner": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Campaign Active Status` | string |  |
| `Campaign Status` | string |  |
| `Campaign Type` | string |  |
| `Campaign_Name` | string |  |
| `Company owner` | string |  |
| `Cost` | number |  |
| `id` | string |  |
| `Owner` | string |  |

## Native endpoint

Through the native gyfti API, this operation is `GET /obj/Campaign` (base URL `https://app.gyfti.fr/api/1.1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

