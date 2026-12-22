# Netlify: Disable Site



```
POST https://connect.mindcloud.co/v2/universal/apps/netlify/actions/disable-site/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Netlify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netlify/actions/disable-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "string",
    "reason": "stage3 validation"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netlify/actions/disable-site/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": "string",
      "reason": "stage3 validation"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteId` | list<string> | yes | The Netlify site ID. |
| `reason` | string | yes | Reason for disabling the site. Example: `stage3 validation`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "siteId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `siteId` | string |  |

## Native endpoint

Through the native Netlify API, this operation is `PUT /sites/:site_id/disable` (base URL `https://api.netlify.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/disable-site.md) for the provider-specific parameters and requirements.

