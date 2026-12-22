# Five9: Campaign Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/five9/actions/campaign-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Five9 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/five9/actions/campaign-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domainID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/five9/actions/campaign-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domainID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainID` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Five9 API returns.

## Native endpoint

Through the native Five9 API, this operation is `GET https://api.prod.us.five9.net/acl/v1/domains/:domainID/permissions/campaignmgmt.ani-settings.view` (base URL `https://api.prod.us.five9.net/acl/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/campaign-settings.md) for the provider-specific parameters and requirements.

