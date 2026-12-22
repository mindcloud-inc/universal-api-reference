# Cryptlex: Create Release

Creates a release in Cryptlex.

```
POST https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/create-release/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryptlex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/create-release/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channel": "string",
    "name": "Ava Chen",
    "productId": "string",
    "version": "string",
    "platforms[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/create-release/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channel": "string",
      "name": "Ava Chen",
      "productId": "string",
      "version": "string",
      "platforms[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channel` | string | yes | Release channel. |
| `name` | string | yes | Release name. |
| `productId` | string | yes | Product linked to the release. |
| `version` | string | yes | Release version string. |
| `platforms[]` | array<string> | yes | Platforms supported by the release. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "private": true,
      "productId": "string",
      "published": true,
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "totalFiles": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `createdAt` | date |  |
| `id` | string |  |
| `name` | string |  |
| `private` | boolean |  |
| `productId` | string |  |
| `published` | boolean |  |
| `publishedAt` | date |  |
| `totalFiles` | number |  |
| `updatedAt` | date |  |
| `version` | string |  |

## Native endpoint

Through the native Cryptlex API, this operation is `POST /v3/releases` (base URL `https://api.cryptlex.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-release.md) for the provider-specific parameters and requirements.

