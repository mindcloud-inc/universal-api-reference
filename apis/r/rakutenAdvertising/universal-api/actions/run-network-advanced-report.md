# Rakuten Advertising: Run network advanced report

Retrieves a network advanced report from Rakuten Advertising.

```
POST https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/run-network-advanced-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rakuten Advertising `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/run-network-advanced-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bdate": "string",
    "edate": "string",
    "nid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/run-network-advanced-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bdate": "string",
      "edate": "string",
      "nid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bdate` | string | yes | Report begin date in YYYYMMDD format. |
| `edate` | string | yes | Report end date in YYYYMMDD format. |
| `nid` | string | yes | Network ID for network-scoped reports. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "advertiserId": "string",
      "advertiserName": "Ava Chen",
      "clicks": 1,
      "commissions": 1,
      "networkId": "string",
      "orders": 1,
      "rawRow": {},
      "reportId": "string",
      "rowId": "string",
      "sales": 1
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
| `clicks` | number |  |
| `commissions` | number |  |
| `networkId` | string |  |
| `orders` | number |  |
| `rawRow` | object |  |
| `reportId` | string |  |
| `rowId` | string |  |
| `sales` | number |  |

## Native endpoint

Through the native Rakuten Advertising API, this operation is `GET /advancedreports/1.0` (base URL `https://api.linksynergy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-network-advanced-report.md) for the provider-specific parameters and requirements.

