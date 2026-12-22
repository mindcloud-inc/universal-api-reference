# Cloudmersive: Validate URL Fully

Validates a URL fully in Cloudmersive.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/validate-url-fully/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/validate-url-fully/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/validate-url-fully/run', {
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
| `URL` | string | no | URL to validate fully. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "validDomain": true,
      "validEndpoint": true,
      "validSyntax": true,
      "validUrl": true,
      "wellFormedUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `validDomain` | boolean |  |
| `validEndpoint` | boolean |  |
| `validSyntax` | boolean |  |
| `validUrl` | boolean |  |
| `wellFormedUrl` | string |  |

## Native endpoint

Through the native Cloudmersive API, this operation is `POST /validate/domain/url/full` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-url-fully.md) for the provider-specific parameters and requirements.

