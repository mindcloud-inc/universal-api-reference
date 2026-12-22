# Webflow: List Custom Domains

Retrieves custom domains for a site from Webflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/webflow/actions/list-custom-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webflow/actions/list-custom-domains/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webflow/actions/list-custom-domains/run', {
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
| `siteId` | string | yes | Unique identifier for a Site. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customDomains": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customDomains` | array<object> | Custom domains attached to the site. |

## Native endpoint

Through the native Webflow API, this operation is `GET /sites/:site_id/custom_domains` (base URL `https://api.webflow.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-domains.md) for the provider-specific parameters and requirements.

