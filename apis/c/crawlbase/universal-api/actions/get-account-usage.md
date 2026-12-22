# Crawlbase: Get Account Usage

Retrieves account usage statistics from Crawlbase.

```
POST https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-account-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crawlbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-account-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "product": "crawling-api"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crawlbase/actions/get-account-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "product": "crawling-api"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `product` | list | yes | Crawlbase product to report usage for. One of: `0`, `1`, `2`, `3`, `4`, `5`. Default: `crawling-api`. |
| `previousMonth` | boolean | no | Set true to include current and previous month statistics. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domainStats": [
        {}
      ],
      "remainingCredits": 1,
      "totalDue": 1,
      "totalFailed": 1,
      "totalSuccess": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domainStats` | array<object> | Usage summary by domain. |
| `remainingCredits` | number | Remaining subscription credits when applicable. |
| `totalDue` | number | Amount due in USD for successful requests. |
| `totalFailed` | number | Failed requests in the current month. |
| `totalSuccess` | number | Successful requests in the current month. |

## Native endpoint

Through the native Crawlbase API, this operation is `GET /account` (base URL `https://api.crawlbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-usage.md) for the provider-specific parameters and requirements.

