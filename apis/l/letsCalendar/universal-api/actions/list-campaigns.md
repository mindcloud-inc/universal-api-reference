# Let's Calendar: List Campaigns

Retrieves campaign records from Let's Calendar.

```
POST https://connect.mindcloud.co/v2/universal/apps/letsCalendar/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Let's Calendar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/letsCalendar/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/letsCalendar/actions/list-campaigns/run', {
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
      "campaigns": {
        "currentPage": 1,
        "data": [
          {
            "campaignId": "string",
            "createdOn": "string",
            "endDatetime": "string",
            "startDatetime": "string",
            "subject": "string",
            "timezone": "string",
            "title": "string"
          }
        ],
        "perPage": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaigns.currentPage` | number |  |
| `campaigns.data[].campaignId` | string |  |
| `campaigns.data[].createdOn` | string |  |
| `campaigns.data[].endDatetime` | string |  |
| `campaigns.data[].startDatetime` | string |  |
| `campaigns.data[].subject` | string |  |
| `campaigns.data[].timezone` | string |  |
| `campaigns.data[].title` | string |  |
| `campaigns.perPage` | number |  |
| `campaigns.total` | number |  |

## Native endpoint

Through the native Let's Calendar API, this operation is `GET campaigns` (base URL `https://panel.letscalendar.com/api/lc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

