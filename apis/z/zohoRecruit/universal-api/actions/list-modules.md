# Zoho Recruit: List Modules

Retrieves all modules from Zoho Recruit.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/list-modules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Recruit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/list-modules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/list-modules/run', {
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
      "apiName": "Ava Chen",
      "apiSupported": true,
      "creatable": true,
      "deletable": true,
      "displayField": {},
      "editable": true,
      "filterSupported": true,
      "id": "string",
      "moduleName": "Ava Chen",
      "parentModule": {},
      "pluralLabel": "string",
      "profiles": [
        {}
      ],
      "singularLabel": "string",
      "viewable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiName` | string |  |
| `apiSupported` | boolean |  |
| `creatable` | boolean |  |
| `deletable` | boolean |  |
| `displayField` | object |  |
| `editable` | boolean |  |
| `filterSupported` | boolean |  |
| `id` | string |  |
| `moduleName` | string |  |
| `parentModule` | object |  |
| `pluralLabel` | string |  |
| `profiles` | array<object> |  |
| `singularLabel` | string |  |
| `viewable` | boolean |  |

## Native endpoint

Through the native Zoho Recruit API, this operation is `GET /settings/modules` (base URL `https://recruit.zoho.com/recruit/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-modules.md) for the provider-specific parameters and requirements.

