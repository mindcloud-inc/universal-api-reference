# eCFR: List Title Versions

Retrieves the available versions for a title from eCFR.

```
POST https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/list-title-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eCFR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/list-title-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/list-title-versions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `title` | number | yes | CFR title number, such as 1. |
| `part` | string | no | Optional CFR part identifier to filter versions. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `issueDate` | string | no | Optional issue date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content_versions": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content_versions` | array<object> | Version records for content in the requested CFR title. |
| `meta` | object | Version result metadata. |

## Native endpoint

Through the native eCFR API, this operation is `GET /api/versioner/v1/versions/title-:title.json` (base URL `https://www.ecfr.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-title-versions.md) for the provider-specific parameters and requirements.

