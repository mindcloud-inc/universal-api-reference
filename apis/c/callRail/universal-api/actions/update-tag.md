# CallRail: Update Tag

Updates a tag in CallRail.

```
POST https://connect.mindcloud.co/v2/universal/apps/callRail/actions/update-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallRail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callRail/actions/update-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "account_id": "string",
    "tag_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callRail/actions/update-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "account_id": "string",
      "tag_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `account_id` | string | yes |  |
| `tag_id` | string | yes |  |
| `name` | string | no |  |
| `color` | string | no |  |
| `disabled` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "backgroundColor": "string",
      "color": "string",
      "companyId": "string",
      "createdAt": "string",
      "id": 1,
      "name": "Ava Chen",
      "status": "string",
      "tagLevel": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backgroundColor` | string |  |
| `color` | string |  |
| `companyId` | string |  |
| `createdAt` | string |  |
| `id` | number |  |
| `name` | string |  |
| `status` | string |  |
| `tagLevel` | string |  |

## Native endpoint

Through the native CallRail API, this operation is `PUT /v3/a/:account_id/tags/:tag_id.json` (base URL `https://api.callrail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-tag.md) for the provider-specific parameters and requirements.

