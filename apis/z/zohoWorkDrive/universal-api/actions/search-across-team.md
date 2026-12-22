# Zoho WorkDrive: Search across Team

Finds files and folders in Zoho WorkDrive across a team.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoWorkDrive/actions/search-across-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho WorkDrive `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoWorkDrive/actions/search-across-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoWorkDrive/actions/search-across-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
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
| `teamId` | string | yes | The WorkDrive team ID. |
| `searchQuery` | string | no | Search text to match across names or content. |
| `filterParentId` | string | no | Restrict the search to a specific parent folder. |
| `filterType` | string | no | Filter the results by resource type. |
| `filterDate` | string | no | Use a predefined date filter range. |
| `filterFromDate` | string | no | Start date for the filter range. |
| `filterToDate` | string | no | End date for the filter range. |
| `filterStatus` | string | no | Filter by the WorkDrive file status. |
| `filterCreator` | string | no | Filter by the creator of the resource. |
| `limit` | string | no | Maximum number of records to return. |
| `offset` | string | no | Number of records to skip before returning results. |
| `sort` | string | no | Sort expression for the returned resources. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "id": "string",
      "links": {},
      "relationships": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object | Provider resource attributes. |
| `id` | string | Resource ID. |
| `links` | object | Provider self and related links. |
| `relationships` | object | Provider relationship links. |
| `type` | string | Resource type. |

## Native endpoint

Through the native Zoho WorkDrive API, this operation is `GET /api/v1/teams/:teamId/records` (base URL `{{credentials.accessTokenRequest.api_domain}}/workdrive`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-across-team.md) for the provider-specific parameters and requirements.

