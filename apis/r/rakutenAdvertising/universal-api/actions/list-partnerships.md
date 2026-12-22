# Rakuten Advertising: List partnerships

Retrieves partnerships from Rakuten Advertising.

```
POST https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/list-partnerships/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rakuten Advertising `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/list-partnerships/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/list-partnerships/run', {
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
      "advertiserId": "string",
      "advertiserName": "Ava Chen",
      "advertiserStatus": "string",
      "applyDate": "2026-05-07T12:00:00.000Z",
      "approveDate": "2026-05-07T12:00:00.000Z",
      "network": "string",
      "partnerStatus": "string",
      "statusUpdatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `advertiserId` | string |  |
| `advertiserName` | string |  |
| `advertiserStatus` | string |  |
| `applyDate` | date |  |
| `approveDate` | date |  |
| `network` | string |  |
| `partnerStatus` | string |  |
| `statusUpdatedAt` | date |  |

## Native endpoint

Through the native Rakuten Advertising API, this operation is `GET /v1/partnerships` (base URL `https://api.linksynergy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-partnerships.md) for the provider-specific parameters and requirements.

