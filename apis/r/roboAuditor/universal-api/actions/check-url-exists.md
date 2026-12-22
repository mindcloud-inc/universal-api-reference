# RoboAuditor: Check URL Exists



```
POST https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/check-url-exists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RoboAuditor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/check-url-exists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/check-url-exists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `websiteUrl` | string | yes | Website URL to validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "exist": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `exist` | string | Raw upstream HTTP response summary returned by provider endpoint. |

## Native endpoint

Through the native RoboAuditor API, this operation is `GET /urlExist` (base URL `https://app.siteauditor.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-url-exists.md) for the provider-specific parameters and requirements.

