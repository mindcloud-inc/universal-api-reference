# Docparser: Re-Parse Data

Schedules Docparser documents for re-parsing.

```
POST https://connect.mindcloud.co/v2/universal/apps/docparser/actions/re-parse-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docparser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docparser/actions/re-parse-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parserId": "string",
    "documentIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docparser/actions/re-parse-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parserId": "string",
      "documentIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parserId` | string | yes |  |
| `documentIds[]` | array<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "msg": "string",
      "totalReparsed": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `msg` | string |  |
| `totalReparsed` | number |  |

## Native endpoint

Through the native Docparser API, this operation is `POST /v1/document/reparse/:PARSER_ID` (base URL `https://api.docparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/re-parse-data.md) for the provider-specific parameters and requirements.

