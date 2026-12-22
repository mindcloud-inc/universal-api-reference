# eCFR: Get Full Title XML

Retrieves the full XML for a title from eCFR.

```
POST https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-full-title-xml/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eCFR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-full-title-xml/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-full-title-xml/run', {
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
| `part` | string | no | Optional CFR part identifier to limit returned XML, such as 1. |
| `section` | string | no | Optional section identifier, such as 1.1. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | XML content returned by the eCFR full-content endpoint. |

## Native endpoint

Through the native eCFR API, this operation is `GET /api/versioner/v1/full/:date/title-:title.xml` (base URL `https://www.ecfr.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-full-title-xml.md) for the provider-specific parameters and requirements.

