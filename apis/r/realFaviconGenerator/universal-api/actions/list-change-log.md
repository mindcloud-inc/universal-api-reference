# RealFaviconGenerator: List change log



```
POST https://connect.mindcloud.co/v2/universal/apps/realFaviconGenerator/actions/list-change-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RealFaviconGenerator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realFaviconGenerator/actions/list-change-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/realFaviconGenerator/actions/list-change-log/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `since` | string | no | Only return changes after this existing RealFaviconGenerator version, such as 0.5. Example: `0.5`. |
| `format` | list | no | Human-readable description format returned by the API. One of: `html`, `markdown`. Default: `html`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "importance": "string",
      "relevance": {},
      "updateOrNot": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date | Release date from the provider response. |
| `description` | string | Release description in the requested format. |
| `importance` | string | Provider importance label. |
| `relevance` | object | Relevance flags for automated and manual updates. |
| `updateOrNot` | string | Provider guidance about whether to update. |
| `version` | string | RealFaviconGenerator package version. |

## Native endpoint

Through the native RealFaviconGenerator API, this operation is `GET /change-log` (base URL `https://realfavicongenerator.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-change-log.md) for the provider-specific parameters and requirements.

