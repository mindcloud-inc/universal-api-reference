# PhantomBuster: Get Script

Retrieves a script from PhantomBuster.

```
POST https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-script/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhantomBuster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-script/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-script/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `branch` | string | no |  |
| `environment` | list | no | One of: `release`, `staging`. |
| `id` | string | yes | The PhantomBuster script ID to fetch. |
| `withCode` | list | no | One of: `release`, `staging`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessList": [
        "string"
      ],
      "branch": "string",
      "categories": [
        "string"
      ],
      "code": "string",
      "description": "string",
      "environment": "string",
      "id": "string",
      "inputIcon": "string",
      "isDeprecated": true,
      "markdown": "string",
      "name": "Ava Chen",
      "orgId": "string",
      "orgSlug": "string",
      "outputIcon": "string",
      "reservedAgentSlots": 1,
      "reservedAgentSlotsFactor": 1,
      "slug": "string",
      "status": {
        "description": "string",
        "type": "string"
      },
      "unlisted": true,
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessList` | array<string> |  |
| `branch` | string |  |
| `categories` | array<string> |  |
| `code` | string |  |
| `description` | string |  |
| `environment` | string |  |
| `id` | string |  |
| `inputIcon` | string |  |
| `isDeprecated` | boolean |  |
| `markdown` | string |  |
| `name` | string |  |
| `orgId` | string |  |
| `orgSlug` | string |  |
| `outputIcon` | string |  |
| `reservedAgentSlots` | number |  |
| `reservedAgentSlotsFactor` | number |  |
| `slug` | string |  |
| `status.description` | string |  |
| `status.type` | string |  |
| `unlisted` | boolean |  |
| `visibility` | string |  |

## Native endpoint

Through the native PhantomBuster API, this operation is `GET /scripts/fetch` (base URL `https://api.phantombuster.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-script.md) for the provider-specific parameters and requirements.

