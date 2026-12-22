# Ortto: Export Campaign Data



```
POST https://connect.mindcloud.co/v2/universal/apps/ortto/actions/export-campaign-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ortto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ortto/actions/export-campaign-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ortto/actions/export-campaign-data/run', {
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
| `type` | string | no | Single campaign type filter. |
| `types[]` | array<string> | no | List of campaign types to return. |
| `state` | string | no | Campaign state filter. |
| `folderId` | string | no | Folder ID filter. |
| `campaignIds[]` | array<string> | no | Specific campaign IDs to return. |
| `limit` | number | no | Maximum campaigns to return. |
| `offset` | number | no | Body offset for pagination. |
| `q` | string | no | Campaign name search query. |
| `sortOrder` | string | no | Sort direction. |
| `sort` | string | no | Sort field. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "folderId": "string",
      "hasMore": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folderId` | string |  |
| `hasMore` | boolean |  |

## Native endpoint

Through the native Ortto API, this operation is `POST /campaign/get-all` (base URL `{{credentials.apiBaseUrl}}/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-campaign-data.md) for the provider-specific parameters and requirements.

