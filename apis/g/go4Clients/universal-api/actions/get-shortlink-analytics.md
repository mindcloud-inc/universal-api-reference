# Go4Clients: Get Shortlink Analytics

Retrieves shortlink campaign analytics from Go4Clients.

```
POST https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-shortlink-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Go4Clients `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-shortlink-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-shortlink-analytics/run', {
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
| `uniqueCampaignID` | string | no | Campaign ID to filter analytics for one shortlink campaign. Example: `69dd271fcc9a80000773ba02`. |
| `start` | number | no | Initial pagination offset. Example: `0`. |
| `limit` | number | no | Page size, maximum 5000. Example: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        {}
      ],
      "number": 1,
      "numberOfElements": 1,
      "size": 1,
      "totalElements": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | array<object> | Shortlink analytics rows for the requested campaign. |
| `number` | number | Current page number. |
| `numberOfElements` | number | Number of elements in the current page. |
| `size` | number | Requested page size. |
| `totalElements` | number | Total analytics records returned by the query. |
| `totalPages` | number | Total number of pages in the analytics response. |

## Native endpoint

Through the native Go4Clients API, this operation is `GET /api/analytics/shortlink/v1.0` (base URL `https://cloud.go4clients.com:8580`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shortlink-analytics.md) for the provider-specific parameters and requirements.

