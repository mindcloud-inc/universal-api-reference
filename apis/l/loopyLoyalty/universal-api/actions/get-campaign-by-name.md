# Loopy Loyalty: Get Campaign By Name



```
POST https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-campaign-by-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loopy Loyalty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-campaign-by-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Codex Stage3 Campaign 1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-campaign-by-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Codex Stage3 Campaign 1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Campaign name to look up. Example: `Codex Stage3 Campaign 1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "business": {
        "website": "string"
      },
      "collectValue": "string",
      "createTime": "string",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "organisationName": "Ava Chen",
      "status": 1,
      "type": "string",
      "updateTime": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `business.website` | string | Business website. |
| `collectValue` | string | Stamp collection rule. |
| `createTime` | string | Campaign create timestamp. |
| `description` | string | Campaign description. |
| `id` | string | Campaign ID. |
| `name` | string | Campaign name. |
| `organisationName` | string | Organisation name. |
| `status` | number | Campaign status. |
| `type` | string | Campaign type. |
| `updateTime` | string | Campaign update timestamp. |

## Native endpoint

Through the native Loopy Loyalty API, this operation is `GET /campaign/name/:name` (base URL `https://api.loopyloyalty.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-by-name.md) for the provider-specific parameters and requirements.

