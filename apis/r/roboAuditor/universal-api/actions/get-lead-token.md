# RoboAuditor: Get Lead Token



```
POST https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/get-lead-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RoboAuditor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/get-lead-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domainId": 1,
    "token": "string",
    "websiteUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/get-lead-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domainId": 1,
      "token": "string",
      "websiteUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainId` | number | yes | Domain identifier (numeric). |
| `token` | string | yes | Report token value. |
| `websiteUrl` | string | yes | Website URL associated with the lead/report token. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `token` | string | Resolved lead token returned by the provider. |

## Native endpoint

Through the native RoboAuditor API, this operation is `POST /lead/getToken` (base URL `https://app.siteauditor.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lead-token.md) for the provider-specific parameters and requirements.

