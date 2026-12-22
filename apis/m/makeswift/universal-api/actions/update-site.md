# Makeswift: Update Site

Updates an existing site in Makeswift.

```
POST https://connect.mindcloud.co/v2/universal/apps/makeswift/actions/update-site/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Makeswift `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/makeswift/actions/update-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/makeswift/actions/update-site/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteId` | string | yes | The site ID to update. |
| `name` | string | no | Updated name for the site. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultLocale": "string",
      "hostOrigin": "string",
      "id": "string",
      "name": "Ava Chen",
      "object": "string",
      "publicApiKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultLocale` | string |  |
| `hostOrigin` | string |  |
| `id` | string |  |
| `name` | string |  |
| `object` | string |  |
| `publicApiKey` | string |  |

## Native endpoint

Through the native Makeswift API, this operation is `PATCH /v2/sites/:siteId` (base URL `https://api.makeswift.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-site.md) for the provider-specific parameters and requirements.

