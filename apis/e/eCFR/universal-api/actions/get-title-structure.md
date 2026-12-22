# eCFR: Get Title Structure

Retrieves a title structure from eCFR.

```
POST https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-title-structure/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eCFR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-title-structure/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-title-structure/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "children": [
        {}
      ],
      "identifier": "string",
      "label": "string",
      "label_description": "string",
      "label_level": "string",
      "reserved": true,
      "size": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `children` | array<object> | Child hierarchy nodes. |
| `identifier` | string | CFR hierarchy identifier. |
| `label` | string | Display label for the hierarchy node. |
| `label_description` | string | Description for the hierarchy node. |
| `label_level` | string | Label level for the hierarchy node. |
| `reserved` | boolean | Whether this hierarchy node is reserved. |
| `size` | number | Approximate content size. |
| `type` | string | Hierarchy node type. |

## Native endpoint

Through the native eCFR API, this operation is `GET /api/versioner/v1/structure/:date/title-:title.json` (base URL `https://www.ecfr.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-title-structure.md) for the provider-specific parameters and requirements.

