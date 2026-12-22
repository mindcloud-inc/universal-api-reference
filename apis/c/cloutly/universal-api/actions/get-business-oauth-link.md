# Cloutly: Get Business OAuth Link

Retrieves a business source auth link from Cloutly.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloutly/actions/get-business-oauth-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloutly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloutly/actions/get-business-oauth-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloutly/actions/get-business-oauth-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessId` | string | yes | Business ID from Cloutly. |
| `logoSrc` | string | no | Logo URL shown during provider connection. |
| `redirect` | string | no | URL to send the user back to after OAuth. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cloutly API returns.

## Native endpoint

Through the native Cloutly API, this operation is `POST https://marketplace.cloutly.com/api/v2/businesses/:businessId/auth-link` (base URL `https://app.cloutly.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-business-oauth-link.md) for the provider-specific parameters and requirements.

