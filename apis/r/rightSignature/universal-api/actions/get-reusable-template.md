# RightSignature: Get Reusable Template

Retrieves a specific reusable template from RightSignature.

```
POST https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-reusable-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RightSignature `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-reusable-template/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-reusable-template/run', {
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
| `id` | string | yes | Reusable Template ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "creator": {},
      "distributionMethod": "string",
      "expiresIn": 1,
      "filename": "Ava Chen",
      "id": "string",
      "identityMethod": "string",
      "kba": true,
      "mergeFieldComponents": [
        "string"
      ],
      "name": "Ava Chen",
      "pageImageUrls": [
        "https://example.com"
      ],
      "passcode": true,
      "roles": [
        {}
      ],
      "sharedWith": [
        "string"
      ],
      "signerSequencing": true,
      "tags": {},
      "thumbnailUrl": "https://example.com",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `creator` | object |  |
| `distributionMethod` | string |  |
| `expiresIn` | number |  |
| `filename` | string |  |
| `id` | string |  |
| `identityMethod` | string |  |
| `kba` | boolean |  |
| `mergeFieldComponents` | array<string> |  |
| `name` | string |  |
| `pageImageUrls` | array<string> |  |
| `passcode` | boolean |  |
| `roles` | array<object> |  |
| `sharedWith` | array<string> |  |
| `signerSequencing` | boolean |  |
| `tags` | object |  |
| `thumbnailUrl` | string |  |
| `updatedAt` | date |  |
| `userId` | string |  |

## Native endpoint

Through the native RightSignature API, this operation is `GET /reusable_templates/:id` (base URL `https://api.rightsignature.com/public/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-reusable-template.md) for the provider-specific parameters and requirements.

