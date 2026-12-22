# Zubie: Apply Tag

Applies a tag in Zubie.

```
POST https://connect.mindcloud.co/v2/universal/apps/zubie/actions/apply-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zubie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zubie/actions/apply-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entity_keys[]": [
      "string"
    ],
    "tag_key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zubie/actions/apply-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entity_keys[]": ["string"],
      "tag_key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entity_keys[]` | array<string> | yes | Keys of entities to add or remove the tag from. |
| `tag_key` | string | yes | Unique tag key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "entity_keys": [
        "string"
      ],
      "tag_key": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string |  |
| `entity_keys` | array<string> |  |
| `tag_key` | string |  |

## Native endpoint

Through the native Zubie API, this operation is `POST /tag/{tag_key}/apply` (base URL `https://api.zubiecar.com/api/v2/zinc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/apply-tag.md) for the provider-specific parameters and requirements.

