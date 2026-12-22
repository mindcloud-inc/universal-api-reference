# Affinda: Get specific document

Retrieves a specific document from Affinda.

```
POST https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Affinda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `compact` | string | no | If "true", the response is compacted to annotations' parsed data. Annotations' meta data are excluded. Default is "false". |
| `format` | string | no | Specify which format you want the response to be. Default is "json" |
| `identifier` | string | yes | Document's identifier |
| `snakeCase` | string | no | Whether to return the response in snake_case instead of camelCase. Default is false. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "error": {},
      "extractor": "string",
      "meta": {},
      "warnings": [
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
| `data` | object |  |
| `error` | object |  |
| `extractor` | string |  |
| `meta` | object |  |
| `warnings` | array<object> |  |

## Native endpoint

Through the native Affinda API, this operation is `GET /v3/documents/:identifier` (base URL `https://api.us1.affinda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document.md) for the provider-specific parameters and requirements.

