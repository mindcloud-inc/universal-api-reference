# Datalyse: Get Leads

Retrieves contacts or companies from Datalyse.

```
POST https://connect.mindcloud.co/v2/universal/apps/datalyse/actions/get-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datalyse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datalyse/actions/get-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datalyse/actions/get-leads/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | no | Show only results for this agent ID (optional) |
| `dateFrom` | string | no | Start date for filtering results (optional, format: YYYY-MM-DD) |
| `dateTo` | string | no | End date for filtering results (optional, format: YYYY-MM-DD) |
| `filterEmail` | string | no | Filter by contact email (optional) |
| `filterName` | string | no | Filter by contact name (optional) |
| `filterType` | string | no | Filter type for the search value (optional) |
| `page` | string | no | Page number Default: `1`. |
| `resultsPerPage` | string | no | Maximum number of results to display Default: `20`. |
| `searchValue` | string | no | Text to search for (optional) |
| `statusId` | string | no | Show only results with this status (optional) |
| `timezone` | string | no | Timezone for date filtering (optional, example: Europe/Madrid) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string | API response status |

## Native endpoint

Through the native Datalyse API, this operation is `POST /api/1.0/leads/get.json` (base URL `https://api.datalyse.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-leads.md) for the provider-specific parameters and requirements.

