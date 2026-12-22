# Quickbase: Get Records Modified Since

Retrieves Quickbase records modified after a specified timestamp.

```
POST https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/get-records-modified-since/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quickbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/get-records-modified-since/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "after": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/get-records-modified-since/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "after": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | The Quickbase table identifier. |
| `after` | date | yes | ISO-8601 UTC timestamp to check for changes after. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fieldList[]` | array<number> | no | Optional field IDs to traverse for dependency-aware change detection. |
| `includeDetails` | boolean | no | Whether to include the individual record changes in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "changes": [
        {}
      ],
      "count": 1,
      "deletesTruncated": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changes` | array<object> | The individual record changes when details are included. |
| `count` | number | The number of detected changes. |
| `deletesTruncated` | boolean | Whether delete details were truncated. |

## Native endpoint

Through the native Quickbase API, this operation is `POST v1/records/modifiedSince` (base URL `https://api.quickbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-records-modified-since.md) for the provider-specific parameters and requirements.

