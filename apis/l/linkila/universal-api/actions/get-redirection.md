# Linkila: Get Redirection

Retrieves a destination URL from Linkila and logs access.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkila/actions/get-redirection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Linkila `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkila/actions/get-redirection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkila/actions/get-redirection/run', {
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
| `shortURL` | string | no | Short URL to resolve. Provide either Short URL or Link ID. |
| `linkId` | string | no | Link ID to resolve. Provide either Short URL or Link ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | no | Optional request IP address context for redirection resolution. |
| `headers` | object | no | Optional request headers object for redirection resolution. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "destination_url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Resolved redirection response object. |
| `data.destination_url` | string | Destination URL returned for the resolved short link. |

## Native endpoint

Through the native Linkila API, this operation is `POST /redirection` (base URL `https://app.linkila.com/integrations/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-redirection.md) for the provider-specific parameters and requirements.

