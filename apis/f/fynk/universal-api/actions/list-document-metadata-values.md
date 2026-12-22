# fynk: List Document Metadata Values

Retrieves metadata values for a document in fynk.

```
POST https://connect.mindcloud.co/v2/universal/apps/fynk/actions/list-document-metadata-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a fynk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fynk/actions/list-document-metadata-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "document": "25c718b2-be8b-44e7-858f-3152e7380022"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fynk/actions/list-document-metadata-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `document` | string | yes | The document UUID. Default: `25c718b2-be8b-44e7-858f-3152e7380022`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |

## Native endpoint

Through the native fynk API, this operation is `GET /documents/:document/metadata-values` (base URL `https://app.fynk.com/v1/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-document-metadata-values.md) for the provider-specific parameters and requirements.

