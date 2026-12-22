# Octanist: Get Ad Spend

Retrieves ad spend data from Octanist.

```
POST https://connect.mindcloud.co/v2/universal/apps/octanist/actions/get-ad-spend/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Octanist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/octanist/actions/get-ad-spend/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "2026-03-01",
    "endDate": "2026-03-25"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/octanist/actions/get-ad-spend/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "2026-03-01",
      "endDate": "2026-03-25"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes | Start date in YYYY-MM-DD format. Example: `2026-03-01`. |
| `endDate` | string | yes | End date in YYYY-MM-DD format. Example: `2026-03-25`. |
| `platform` | string | no | Filter ad spend by platform. Example: `googleads`. |
| `groupBy` | string | no | Dimension to group ad spend by. Default: `date`. |
| `limit` | number | no | Results per page. Default: `100`. |
| `page` | number | no | Page number. Default: `1`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Octanist API returns.

## Native endpoint

Through the native Octanist API, this operation is `POST /ad-spend` (base URL `https://octanist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ad-spend.md) for the provider-specific parameters and requirements.

