# Zoominfo: Enrich Hashtags

Enriches company hashtags with ZoomInfo data.

```
POST https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-hashtags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoominfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-hashtags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-hashtags/run', {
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
| `companyId` | string | no | The id of the company for which you want to view hashtags |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categorizedFlag": true,
      "description": "string",
      "displayLabel": "string",
      "displayScore": "string",
      "group": "string",
      "hidden": true,
      "label": "string",
      "parentCategory": "string",
      "priority": 1,
      "searchString": "string",
      "tag": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categorizedFlag` | boolean |  |
| `description` | string |  |
| `displayLabel` | string |  |
| `displayScore` | string |  |
| `group` | string |  |
| `hidden` | boolean |  |
| `label` | string |  |
| `parentCategory` | string |  |
| `priority` | number |  |
| `searchString` | string |  |
| `tag` | string |  |

## Native endpoint

Through the native Zoominfo API, this operation is `POST enrich/hashtag` (base URL `https://api.zoominfo.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-hashtags.md) for the provider-specific parameters and requirements.

