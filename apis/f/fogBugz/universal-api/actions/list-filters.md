# FogBugz: List Filters

Retrieves filters from FogBugz.

```
POST https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FogBugz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-filters/run', {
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
      "data": {
        "filters": [
          "string"
        ],
        "sFilter": "string",
        "type": "string"
      },
      "errorCode": {},
      "maxCacheAge": {},
      "meta": {
        "clientVersionAllowed": {
          "max": 1,
          "min": 1
        },
        "jsdbInvalidator": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.filters[]` | string |  |
| `data.sFilter` | string |  |
| `data.type` | string |  |
| `errorCode` | object |  |
| `maxCacheAge` | object |  |
| `meta.clientVersionAllowed.max` | number |  |
| `meta.clientVersionAllowed.min` | number |  |
| `meta.jsdbInvalidator` | string |  |

## Native endpoint

Through the native FogBugz API, this operation is `POST /listFilters` (base URL `{{credentials.siteUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-filters.md) for the provider-specific parameters and requirements.

