# DatoCMS: Get Record

Retrieves a record from DatoCMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/get-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DatoCMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/get-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": "LtUziyVcQpaAiV81ERJSMg"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/get-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": "LtUziyVcQpaAiV81ERJSMg"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemId` | string | yes | Example: `LtUziyVcQpaAiV81ERJSMg`. |
| `version` | string | no | Whether to return the currently published version (`published`) or latest available (`current`, default). Example: `current`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nested` | boolean | no | For Modular Content, Structured Text and Single Block fields. If set, returns full payload for nested blocks instead of IDs. Example: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "id": "string",
      "meta": {},
      "relationships": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object | Record attributes |
| `id` | string | Record ID |
| `meta` | object | Record state metadata |
| `relationships` | object | Linked resources |
| `type` | string | Resource type |

## Native endpoint

Through the native DatoCMS API, this operation is `GET /items/:itemId` (base URL `https://site-api.datocms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-record.md) for the provider-specific parameters and requirements.

