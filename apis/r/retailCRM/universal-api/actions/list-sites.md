# retailCRM: List Sites

Retrieves sites from retailCRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/retailCRM/actions/list-sites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a retailCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retailCRM/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/retailCRM/actions/list-sites/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "catalogId": "string",
      "code": "string",
      "countryIso": "string",
      "currency": "string",
      "defaultForCrm": true,
      "id": 1,
      "isCatalogMainSite": true,
      "isDemo": true,
      "loadFromYml": true,
      "name": "Ava Chen",
      "ordering": 1,
      "url": "https://example.com",
      "usedInSimlaweb": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `catalogId` | string |  |
| `code` | string |  |
| `countryIso` | string |  |
| `currency` | string |  |
| `defaultForCrm` | boolean |  |
| `id` | number |  |
| `isCatalogMainSite` | boolean |  |
| `isDemo` | boolean |  |
| `loadFromYml` | boolean |  |
| `name` | string |  |
| `ordering` | number |  |
| `url` | string |  |
| `usedInSimlaweb` | boolean |  |

## Native endpoint

Through the native retailCRM API, this operation is `GET /reference/sites` (base URL `{{credentials.accountUrl}}/api/v5`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sites.md) for the provider-specific parameters and requirements.

