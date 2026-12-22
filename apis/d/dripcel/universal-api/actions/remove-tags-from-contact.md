# Dripcel: Remove Tags from Contact

Updates a contact to remove tags in Dripcel.

```
POST https://connect.mindcloud.co/v2/universal/apps/dripcel/actions/remove-tags-from-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dripcel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dripcel/actions/remove-tags-from-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cell": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dripcel/actions/remove-tags-from-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cell": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cell` | string | yes |  |
| `tagIds[]` | array<string> | no | The tag IDs to remove from the contact. |
| `tags[]` | array<string> | no | The tag names to remove from the contact. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "acknowledged": true,
        "matchedCount": 1,
        "modifiedCount": 1,
        "upsertedCount": 1,
        "upsertedId": {}
      },
      "ok": true,
      "requestId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.acknowledged` | boolean |  |
| `data.matchedCount` | number |  |
| `data.modifiedCount` | number |  |
| `data.upsertedCount` | number |  |
| `data.upsertedId` | object |  |
| `ok` | boolean |  |
| `requestId` | string |  |

## Native endpoint

Through the native Dripcel API, this operation is `PUT /contacts/:cell/tag/remove` (base URL `https://api.dripcel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-tags-from-contact.md) for the provider-specific parameters and requirements.

