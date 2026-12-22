# UKG Ready: List Cost Centers



```
POST https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/list-cost-centers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UKG Ready `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/list-cost-centers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/list-cost-centers/run', {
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
| `companyID` | string | no | Company ID to query. Leave blank to use the company from your connection. Default: `{{credentials.companyId}}`. Example: `Uses the connected company`. |
| `tree_index` | number | no | Default: `0`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native UKG Ready API returns.

## Native endpoint

Through the native UKG Ready API, this operation is `GET /v2/companies/:cid/config/cost-centers` (base URL `https://{{credentials.hostname}}/ta/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-cost-centers.md) for the provider-specific parameters and requirements.

