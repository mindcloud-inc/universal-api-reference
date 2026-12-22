# Fingertip: Update Site



```
POST https://connect.mindcloud.co/v2/universal/apps/fingertip/actions/update-site/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fingertip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fingertip/actions/update-site/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fingertip/actions/update-site/run', {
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
| `businessType` | string | no | Type of business the site represents, can be null |
| `description` | string | no | Description of the site, can be null |
| `homePageId` | string | no | ID of the site's home page, can be null |
| `locationId` | string | no | ID of the associated location, can be null |
| `name` | string | no | Name of the site |
| `siteId` | string | yes | ID of the site to update |
| `slug` | string | no | URL-friendly identifier for the site |
| `status` | string | no | Current status of the site |
| `timeZone` | string | no | Time zone for the site, can be null |
| `workspaceId` | string | no | ID of the workspace this site belongs to, can be null |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Fingertip API returns.

## Native endpoint

Through the native Fingertip API, this operation is `PATCH /v1/sites/:siteId` (base URL `https://api.fingertip.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-site.md) for the provider-specific parameters and requirements.

