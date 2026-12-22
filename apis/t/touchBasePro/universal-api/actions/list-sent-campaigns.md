# TouchBasePro: List Sent Campaigns

Retrieves sent campaigns from TouchBasePro.

```
POST https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/list-sent-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TouchBasePro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/list-sent-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/list-sent-campaigns/run', {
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
      "campaignId": "string",
      "fromEmail": "ava@example.com",
      "fromName": "Ava Chen",
      "name": "Ava Chen",
      "replyTo": "string",
      "sentDate": "2026-05-07T12:00:00.000Z",
      "subject": "string",
      "totalRecipients": 1,
      "webVersionTextUrl": "https://example.com",
      "webVersionUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | string |  |
| `fromEmail` | string |  |
| `fromName` | string |  |
| `name` | string |  |
| `replyTo` | string |  |
| `sentDate` | date |  |
| `subject` | string |  |
| `totalRecipients` | number |  |
| `webVersionTextUrl` | string |  |
| `webVersionUrl` | string |  |

## Native endpoint

Through the native TouchBasePro API, this operation is `GET /email/clients/campaigns` (base URL `https://api.touchbasepro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sent-campaigns.md) for the provider-specific parameters and requirements.

