# Webflow: Publish Site

Publishes a site in Webflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/webflow/actions/publish-site/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webflow/actions/publish-site/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webflow/actions/publish-site/run', {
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
| `siteId` | string | yes | Unique identifier of the site. |
| `customDomains[]` | array<string> | no | Optional list of custom domain IDs to publish. |
| `publishToWebflowSubdomain` | boolean | no | Set true to publish to the Webflow subdomain. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customDomains": [
        {}
      ],
      "publishToWebflowSubdomain": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customDomains` | array<object> | Custom domains included in the publish operation. |
| `publishToWebflowSubdomain` | boolean | Whether the site was published to the Webflow subdomain. |

## Native endpoint

Through the native Webflow API, this operation is `POST /sites/:site_id/publish` (base URL `https://api.webflow.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/publish-site.md) for the provider-specific parameters and requirements.

