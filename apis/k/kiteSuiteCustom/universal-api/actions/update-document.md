# Kite Suite: Update document



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "body": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "body": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Document ID |
| `body` | object | yes | Request body |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "access": {},
      "childNodes": [
        "string"
      ],
      "documentName": "Ava Chen",
      "file": {},
      "isTrashed": true,
      "owner": "string",
      "pages": [
        "string"
      ],
      "parentNodes": [
        "string"
      ],
      "peoples": [
        "string"
      ],
      "project": "string",
      "shareWithAnyone": [
        "string"
      ],
      "starredDoc": [
        "string"
      ],
      "type": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | ID of the Document |
| `access` | object |  |
| `childNodes` | array | array of pages |
| `documentName` | string | title of document |
| `file` | object |  |
| `isTrashed` | boolean | trash status of this document |
| `owner` | string | owner of the this Document |
| `pages` | array |  |
| `parentNodes` | array | array of documents |
| `peoples` | array |  |
| `project` | string | project ID of project |
| `shareWithAnyone` | array | array of users |
| `starredDoc` | array |  |
| `type` | string | title of document |
| `workspace` | string | ID of workspace |

## Native endpoint

Through the native Kite Suite API, this operation is `PATCH /api/v1/document/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-document.md) for the provider-specific parameters and requirements.

