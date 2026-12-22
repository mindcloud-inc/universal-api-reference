# Trint: Export File as Telestream Vantage XML

Exports a file as Telestream Vantage XML from Trint.

```
POST https://connect.mindcloud.co/v2/universal/apps/trint/actions/export-file-as-telestream-vantage-xml/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trint/actions/export-file-as-telestream-vantage-xml/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trintId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trint/actions/export-file-as-telestream-vantage-xml/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trintId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trintId` | string | yes | The Trint file identifier to export. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `title` | string | Exported asset title. |
| `url` | string | Temporary download URL for the exported asset. |

## Native endpoint

Through the native Trint API, this operation is `GET /export/vantage-xml/:trintId` (base URL `https://api.trint.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-file-as-telestream-vantage-xml.md) for the provider-specific parameters and requirements.

