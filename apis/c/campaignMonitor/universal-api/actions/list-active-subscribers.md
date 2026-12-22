# Campaign Monitor: List Active Subscribers

Retrieves active subscribers from a Campaign Monitor list.

```
POST https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/list-active-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campaign Monitor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/list-active-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/list-active-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | Campaign Monitor list identifier. |
| `date` | string | no | Return subscribers who became active on or after this date in YYYY-MM-DD format. |
| `page` | number | no | Results page to retrieve. Default is 1. |
| `pageSize` | number | no | Number of records to retrieve per results page. Default is 1000. |
| `orderField` | string | no | Field used to order results: email, name, or date. |
| `orderDirection` | string | no | Direction used to order results: asc or desc. |
| `includeTrackingPreference` | boolean | no | Include subscriber consent-to-track values. Default is false. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "numberOfPages": 1,
      "orderDirection": "string",
      "pageNumber": 1,
      "pageSize": 1,
      "recordsOnThisPage": 1,
      "results": [
        {}
      ],
      "resultsOrderedBy": "string",
      "totalNumberOfRecords": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `numberOfPages` | number | Total number of pages available. |
| `orderDirection` | string | Direction used to order the result set. |
| `pageNumber` | number | Current response page number. |
| `pageSize` | number | Number of records returned per page. |
| `recordsOnThisPage` | number | Number of subscriber records in the current page. |
| `results` | array<object> | Active subscriber rows returned by Campaign Monitor. |
| `resultsOrderedBy` | string | Field used to order the result set. |
| `totalNumberOfRecords` | number | Total number of matching subscriber records. |

## Native endpoint

Through the native Campaign Monitor API, this operation is `GET /lists/:listId/active.json` (base URL `https://api.createsend.com/api/v3.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-subscribers.md) for the provider-specific parameters and requirements.

