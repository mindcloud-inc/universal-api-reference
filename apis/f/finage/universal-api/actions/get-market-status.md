# Finage: Get Market Status

Retrieves market status from Finage.

```
POST https://connect.mindcloud.co/v2/universal/apps/finage/actions/get-market-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finage/actions/get-market-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finage/actions/get-market-status/run', {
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
| `country` | string | no | Country code to check market status for. Example: `US`. |
| `currencies` | boolean | no | Include forex and crypto market status in the response. Default: `true`. |
| `holidays` | boolean | no | Include market holidays for the selected country. Default: `false`. |
| `tradingHours` | boolean | no | Include regular trading hours in the response. Default: `false`. |
| `extendedHours` | boolean | no | Include extended-hours status in the response. Default: `false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Finage API returns.

## Native endpoint

Through the native Finage API, this operation is `GET /marketstatus` (base URL `https://api.finage.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-market-status.md) for the provider-specific parameters and requirements.

