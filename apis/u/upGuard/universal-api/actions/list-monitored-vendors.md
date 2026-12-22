# UpGuard: List Monitored Vendors

Retrieves monitored vendors from your UpGuard portfolio.

```
POST https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-monitored-vendors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UpGuard `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-monitored-vendors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-monitored-vendors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeAdHocReports` | boolean | no | Include vendors that already have an ad hoc report in the results. |
| `labels[]` | array<string> | no | Filter vendors by the provided labels. Accepts multiple values in one string, delimited by `,`. |
| `includeRisks` | boolean | no | Include risks in each vendor result. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "totalResults": 1,
      "vendors": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `totalResults` | number |  |
| `vendors` | object |  |

## Native endpoint

Through the native UpGuard API, this operation is `GET /vendors` (base URL `https://cyber-risk.upguard.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-monitored-vendors.md) for the provider-specific parameters and requirements.

