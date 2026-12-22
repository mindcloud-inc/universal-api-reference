# Statistics Netherlands CBS: List Feed Resource Rows

Retrieves feed resource rows from a Statistics Netherlands CBS table.

```
POST https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/list-feed-resource-rows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statistics Netherlands CBS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/list-feed-resource-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceName": "Ava Chen",
    "tableIdentifier": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statisticsNetherlandsCBS/actions/list-feed-resource-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceName": "Ava Chen",
      "tableIdentifier": "string"
    },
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
| `resourceName` | string | yes | Named entity set in the feed service, such as a dimension resource. Required by the service path. |
| `tableIdentifier` | string | yes | CBS StatLine table identifier, for example 83765NED. Required by the feed service path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CategoryGroupID": 1,
      "Description": "string",
      "DetailRegionCode": "string",
      "Key": "string",
      "Municipality": "string",
      "Title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CategoryGroupID` | number | Category group ID when present. |
| `Description` | string | Feed resource row description. |
| `DetailRegionCode` | string | Detailed region code when present. |
| `Key` | string | Feed resource row key. |
| `Municipality` | string | Municipality code when present. |
| `Title` | string | Feed resource row title. |

## Native endpoint

Through the native Statistics Netherlands CBS API, this operation is `GET /ODataFeed/odata/{{tableIdentifier}}/{{resourceName}}` (base URL `https://opendata.cbs.nl`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-feed-resource-rows.md) for the provider-specific parameters and requirements.

