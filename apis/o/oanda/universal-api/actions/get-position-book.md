# Oanda: Get Position Book

Retrieves position book snapshots from Oanda.

```
POST https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-position-book/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oanda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-position-book/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "instrument": "EUR_USD"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-position-book/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "instrument": "EUR_USD"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | no | The time of the snapshot to fetch. |
| `instrument` | string | yes | Instrument name, for example EUR_USD. Default: `EUR_USD`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "positionBook": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `positionBook` | object | Position book snapshot including buckets. |

## Native endpoint

Through the native Oanda API, this operation is `GET /v3/instruments/:instrument/positionBook` (base URL `https://exchange-rates-api.oanda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-position-book.md) for the provider-specific parameters and requirements.

