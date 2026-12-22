# eCFR: Get Title Ancestry

Retrieves the ancestry for a title from eCFR.

```
POST https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-title-ancestry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eCFR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-title-ancestry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "string",
    "title": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-title-ancestry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "string",
      "title": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | yes | eCFR version date in YYYY-MM-DD format. |
| `title` | number | yes | CFR title number, such as 1. |
| `section` | string | no | Optional section identifier, such as 1.1. |
| `part` | string | no | Optional CFR part identifier, such as 1. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ancestors": [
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
| `ancestors` | array<object> | Ancestor hierarchy nodes for the requested CFR unit. |

## Native endpoint

Through the native eCFR API, this operation is `GET /api/versioner/v1/ancestry/:date/title-:title.json` (base URL `https://www.ecfr.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-title-ancestry.md) for the provider-specific parameters and requirements.

