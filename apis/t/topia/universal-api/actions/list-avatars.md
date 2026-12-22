# Topia: List Avatars

Retrieves available avatars from Topia.

```
POST https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-avatars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Topia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-avatars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-avatars/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profileId` | string | yes | Identifier for the profile. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availableFor": [
        "string"
      ],
      "canUseColors": true,
      "colors": [
        "string"
      ],
      "dancePreviewImage": "string",
      "emotePreviewImage": "string",
      "expressions": [
        "string"
      ],
      "id": "string",
      "isLive": true,
      "name": "Ava Chen",
      "previewImage": "string",
      "sitPreviewImage": "string",
      "spriteSheetId": "string",
      "standPreviewImage": "string",
      "transportPreviewImage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableFor` | array<string> |  |
| `canUseColors` | boolean |  |
| `colors` | array |  |
| `dancePreviewImage` | string |  |
| `emotePreviewImage` | string |  |
| `expressions` | array |  |
| `id` | string |  |
| `isLive` | boolean |  |
| `name` | string |  |
| `previewImage` | string |  |
| `sitPreviewImage` | string |  |
| `spriteSheetId` | string |  |
| `standPreviewImage` | string |  |
| `transportPreviewImage` | string |  |

## Native endpoint

Through the native Topia API, this operation is `GET /v1/avatars/:profileId` (base URL `https://api.topia.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-avatars.md) for the provider-specific parameters and requirements.

