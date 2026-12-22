# Productboard: Get Release

Retrieves a release from your Productboard workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/productboard/actions/get-release/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productboard/actions/get-release/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productboard/actions/get-release/run', {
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
| `id` | string | yes | Release ID from Productboard. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "description": "string",
      "id": "string",
      "links": {},
      "name": "Ava Chen",
      "releaseGroup": {},
      "state": "string",
      "timeframe": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the release is archived. |
| `description` | string | Rich-text release description. |
| `id` | string | Productboard release identifier. |
| `links` | object | API links for the release. |
| `name` | string | Release name. |
| `releaseGroup` | object | Release group reference. |
| `state` | string | Release state. |
| `timeframe` | object | Release timeframe metadata. |

## Native endpoint

Through the native Productboard API, this operation is `GET /releases/:id` (base URL `https://api.productboard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-release.md) for the provider-specific parameters and requirements.

