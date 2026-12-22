# Coda: Get Page

Retrieves page details from a Coda doc.

```
POST https://connect.mindcloud.co/v2/universal/apps/coda/actions/get-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coda/actions/get-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "pageIdOrName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coda/actions/get-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string",
      "pageIdOrName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | list | yes |  |
| `pageIdOrName` | list | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authors": [
        {
          "context": "string",
          "email": "ava@example.com",
          "name": "Ava Chen",
          "type": "string"
        }
      ],
      "browserLink": "https://example.com",
      "children": [
        "string"
      ],
      "contentType": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": {
        "context": "string",
        "email": "ava@example.com",
        "name": "Ava Chen",
        "type": "string"
      },
      "href": "string",
      "id": "string",
      "isEffectivelyHidden": true,
      "isHidden": true,
      "name": "Ava Chen",
      "subtitle": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": {
        "context": "string",
        "email": "ava@example.com",
        "name": "Ava Chen",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authors[].context` | string |  |
| `authors[].email` | string |  |
| `authors[].name` | string |  |
| `authors[].type` | string |  |
| `browserLink` | string |  |
| `children` | array |  |
| `contentType` | string |  |
| `createdAt` | date |  |
| `createdBy.context` | string |  |
| `createdBy.email` | string |  |
| `createdBy.name` | string |  |
| `createdBy.type` | string |  |
| `href` | string |  |
| `id` | string |  |
| `isEffectivelyHidden` | boolean |  |
| `isHidden` | boolean |  |
| `name` | string |  |
| `subtitle` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `updatedBy.context` | string |  |
| `updatedBy.email` | string |  |
| `updatedBy.name` | string |  |
| `updatedBy.type` | string |  |

## Native endpoint

Through the native Coda API, this operation is `GET /docs/:docId/pages/:pageIdOrName` (base URL `https://coda.io/apis/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page.md) for the provider-specific parameters and requirements.

