# Směnné kurzy ČNB: Get CNB SKD Daily

Retrieves the last valid SKD data from Směnné kurzy ČNB.

```
POST https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnbskd-daily/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Směnné kurzy ČNB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnbskd-daily/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnbskd-daily/run', {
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
| `date` | date | no | Example: `2026-04-14`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "skds": [
        {
          "averagePriceToValue": 1,
          "isin": "string",
          "issueCode": "string",
          "issueName": "Ava Chen",
          "nominalValueCZK": "string",
          "nominalValueOfSettlementCZK": {},
          "settlementDate": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `skds[].averagePriceToValue` | number |  |
| `skds[].isin` | string |  |
| `skds[].issueCode` | string |  |
| `skds[].issueName` | string |  |
| `skds[].nominalValueCZK` | string |  |
| `skds[].nominalValueOfSettlementCZK` | object |  |
| `skds[].settlementDate` | string |  |

## Native endpoint

Through the native Směnné kurzy ČNB API, this operation is `GET /skd/daily` (base URL `https://api.cnb.cz/cnbapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cnbskd-daily.md) for the provider-specific parameters and requirements.

