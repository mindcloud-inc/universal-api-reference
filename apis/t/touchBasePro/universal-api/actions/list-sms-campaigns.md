# TouchBasePro: List SMS Campaigns

Retrieves SMS campaigns from your TouchBasePro account.

```
POST https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/list-sms-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TouchBasePro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/list-sms-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/list-sms-campaigns/run', {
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
      "data": [
        [
          {}
        ]
      ],
      "page": 1,
      "pageSize": 1,
      "totalPages": 1,
      "totalRecordCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | array<object> |  |
| `data[].campaignId` | number |  |
| `data[].content` | string |  |
| `data[].date` | date |  |
| `data[].name` | string |  |
| `page` | number |  |
| `pageSize` | number |  |
| `totalPages` | number |  |
| `totalRecordCount` | number |  |

## Native endpoint

Through the native TouchBasePro API, this operation is `GET /sms/campaigns?page={page}&pageSize={pageSize}` (base URL `https://api.touchbasepro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sms-campaigns.md) for the provider-specific parameters and requirements.

