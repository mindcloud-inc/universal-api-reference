# Rebrandly: Delete Query Parameter

Deletes a query parameter from a template in Rebrandly.

```
POST https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/delete-query-parameter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rebrandly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/delete-query-parameter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "93a7720c6c684c2d91e3522d5672d7b5",
    "paramId": "ff4cd13109d34a4b92a4f28d0e4f8cff"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/delete-query-parameter/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "93a7720c6c684c2d91e3522d5672d7b5",
      "paramId": "ff4cd13109d34a4b92a4f28d0e4f8cff"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | Template identifier returned by List Templates. Example: `93a7720c6c684c2d91e3522d5672d7b5`. |
| `paramId` | string | yes | Query parameter identifier returned by List Query Parameters or Create Query Parameter. Example: `ff4cd13109d34a4b92a4f28d0e4f8cff`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rebrandly API returns.

## Native endpoint

Through the native Rebrandly API, this operation is `DELETE https://templating.rebrandly.com/v1/url/querystring/templates/:templateId/params/:paramId` (base URL `https://api.rebrandly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-query-parameter.md) for the provider-specific parameters and requirements.

