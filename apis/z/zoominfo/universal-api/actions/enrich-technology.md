# Zoominfo: Enrich Technology

Enriches technology details with ZoomInfo data.

```
POST https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-technology/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoominfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-technology/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-technology/run', {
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
| `companyId` | string | no | The id of the company for which you want to view technologies |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attribute": "string",
      "category": "string",
      "categoryParent": "string",
      "createdTime": "string",
      "description": "string",
      "domain": "string",
      "logo": "string",
      "modifiedTime": "string",
      "product": "string",
      "tag": "string",
      "vendor": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attribute` | string |  |
| `category` | string |  |
| `categoryParent` | string |  |
| `createdTime` | string |  |
| `description` | string |  |
| `domain` | string |  |
| `logo` | string |  |
| `modifiedTime` | string |  |
| `product` | string |  |
| `tag` | string |  |
| `vendor` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Zoominfo API, this operation is `POST enrich/tech` (base URL `https://api.zoominfo.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-technology.md) for the provider-specific parameters and requirements.

