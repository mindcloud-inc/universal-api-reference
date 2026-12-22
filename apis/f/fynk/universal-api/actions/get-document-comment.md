# fynk: Get Document Comment

Retrieves a document comment from fynk.

```
POST https://connect.mindcloud.co/v2/universal/apps/fynk/actions/get-document-comment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a fynk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fynk/actions/get-document-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "comment": "11111111-1111-1111-1111-111111111111",
    "document": "25c718b2-be8b-44e7-858f-3152e7380022"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fynk/actions/get-document-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "comment": "11111111-1111-1111-1111-111111111111",
      "document": "25c718b2-be8b-44e7-858f-3152e7380022"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `comment` | string | yes | Comment UUID. Default: `11111111-1111-1111-1111-111111111111`. |
| `document` | string | yes | Document UUID. Default: `25c718b2-be8b-44e7-858f-3152e7380022`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |

## Native endpoint

Through the native fynk API, this operation is `GET /documents/:document/comments/:comment` (base URL `https://app.fynk.com/v1/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-comment.md) for the provider-specific parameters and requirements.

