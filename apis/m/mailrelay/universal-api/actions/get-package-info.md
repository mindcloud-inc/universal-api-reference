# Mailrelay: Get Package Info

Retrieves package details from your Mailrelay account.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailrelay/actions/get-package-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mailrelay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailrelay/actions/get-package-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailrelay/actions/get-package-info/run', {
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
      "billingType": "string",
      "limit": 1,
      "packageType": "string",
      "periodStartDate": "2026-05-07T12:00:00.000Z",
      "subscribersLimit": 1,
      "subscribersUsage": 1,
      "usage": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingType` | string |  |
| `limit` | number |  |
| `packageType` | string |  |
| `periodStartDate` | date |  |
| `subscribersLimit` | number |  |
| `subscribersUsage` | number |  |
| `usage` | number |  |

## Native endpoint

Through the native Mailrelay API, this operation is `GET package` (base URL `https://{{credentials.accountDomain}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-package-info.md) for the provider-specific parameters and requirements.

