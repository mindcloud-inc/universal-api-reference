# PixieBrix: Get Registry Brick

Retrieves a brick package from the PixieBrix registry.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-registry-brick/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixieBrix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-registry-brick/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-registry-brick/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | PixieBrix registry package name. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `kind` | string | no | Registry brick kind filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "config": {},
      "id": "string",
      "kind": "string",
      "name": "Ava Chen",
      "sharing": {},
      "updated_at": "2026-05-07T12:00:00.000Z",
      "verbose_name": "Ava Chen",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `config` | object |  |
| `id` | string |  |
| `kind` | string |  |
| `name` | string |  |
| `sharing` | object |  |
| `updated_at` | date |  |
| `verbose_name` | string |  |
| `version` | string |  |

## Native endpoint

Through the native PixieBrix API, this operation is `GET /api/registry/bricks/:name/` (base URL `https://app.pixiebrix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-registry-brick.md) for the provider-specific parameters and requirements.

