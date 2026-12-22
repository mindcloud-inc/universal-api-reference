# Abyssale: Generate All Formats For A Design

Generates multi-format assets asynchronously in Abyssale.

```
POST https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/generate-all-formats-for-a-design/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Abyssale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/generate-all-formats-for-a-design/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "design_id": "string",
    "elements": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/generate-all-formats-for-a-design/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "design_id": "string",
      "elements": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `design_id` | string | yes | Unique identifier (UUID) of the design to generate. |
| `elements` | object | yes | Dictionary of design elements to override for generation. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callback_url` | string | no | Optional webhook URL that receives the completed batch payload. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Abyssale API returns.

## Native endpoint

Through the native Abyssale API, this operation is `POST /async/banner-builder/:design_id/generate` (base URL `https://api.abyssale.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-all-formats-for-a-design.md) for the provider-specific parameters and requirements.

