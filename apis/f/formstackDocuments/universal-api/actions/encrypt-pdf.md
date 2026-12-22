# Formstack Documents: Encrypt PDF

Encrypts a PDF file in Formstack Documents.

```
POST https://connect.mindcloud.co/v2/universal/apps/formstackDocuments/actions/encrypt-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formstack Documents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formstackDocuments/actions/encrypt-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file.name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formstackDocuments/actions/encrypt-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file.name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file.contents` | string | no | Base64-encoded PDF contents |
| `file.name` | string | yes | Name of the PDF file to encrypt |
| `file.url` | string | no | Remote URL for the PDF file to encrypt |
| `password` | string | no | Owner password used to edit permissions |
| `userPassword` | string | no | Password required to open the PDF |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Formstack Documents API returns.

## Native endpoint

Through the native Formstack Documents API, this operation is `POST /tools/encrypt_pdf` (base URL `https://www.webmerge.me/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/encrypt-pdf.md) for the provider-specific parameters and requirements.

