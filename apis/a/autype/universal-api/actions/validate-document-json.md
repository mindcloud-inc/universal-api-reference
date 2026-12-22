# Autype: Validate Document JSON

Validates document JSON content in Autype.

```
POST https://connect.mindcloud.co/v2/universal/apps/autype/actions/validate-document-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Autype `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autype/actions/validate-document-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "config": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autype/actions/validate-document-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "config": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | object | yes |  |
| `strict` | boolean | no | Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": [
        {
          "code": "string",
          "message": "string",
          "path": "string"
        }
      ],
      "valid": true,
      "warnings": [
        {
          "code": "string",
          "message": "string",
          "path": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors[].code` | string |  |
| `errors[].message` | string |  |
| `errors[].path` | string |  |
| `valid` | boolean |  |
| `warnings[].code` | string |  |
| `warnings[].message` | string |  |
| `warnings[].path` | string |  |

## Native endpoint

Through the native Autype API, this operation is `POST /render/validate` (base URL `https://api.autype.com/api/v1/dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-document-json.md) for the provider-specific parameters and requirements.

