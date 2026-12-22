# Rakuten Advertising: Get partnership

Retrieves a partnership from Rakuten Advertising.

```
POST https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/get-partnership/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rakuten Advertising `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/get-partnership/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "advertiserId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/get-partnership/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "advertiserId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `advertiserId` | string | yes | Rakuten advertiser ID. |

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

Through the native Rakuten Advertising API, this operation is `GET /v1/partnerships/{advertiserId}` (base URL `https://api.linksynergy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-partnership.md) for the provider-specific parameters and requirements.

