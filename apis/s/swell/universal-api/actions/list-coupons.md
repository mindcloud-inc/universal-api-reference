# Swell: List Coupons



```
POST https://connect.mindcloud.co/v2/universal/apps/swell/actions/list-coupons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swell `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swell/actions/list-coupons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swell/actions/list-coupons/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "active": true,
      "codes": {
        "count": 1,
        "limit": 1,
        "page": 1,
        "pageCount": 1,
        "results": [
          {
            "code": "string",
            "dateCreated": "2026-05-07T12:00:00.000Z",
            "id": "string",
            "parentId": "string",
            "useCount": 1,
            "useTotal": 1
          }
        ]
      },
      "currency": "string",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "discounts": [
        {
          "type": "string",
          "valuePercent": 1,
          "valueType": "string"
        }
      ],
      "id": "string",
      "multiCodes": true,
      "name": "Ava Chen",
      "useCount": 1,
      "useTotal": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `codes.count` | number |  |
| `codes.limit` | number |  |
| `codes.page` | number |  |
| `codes.pageCount` | number |  |
| `codes.results[].code` | string |  |
| `codes.results[].dateCreated` | date |  |
| `codes.results[].id` | string |  |
| `codes.results[].parentId` | string |  |
| `codes.results[].useCount` | number |  |
| `codes.results[].useTotal` | number |  |
| `currency` | string |  |
| `dateCreated` | date |  |
| `discounts[].type` | string |  |
| `discounts[].valuePercent` | number |  |
| `discounts[].valueType` | string |  |
| `id` | string |  |
| `multiCodes` | boolean |  |
| `name` | string |  |
| `useCount` | number |  |
| `useTotal` | number |  |

## Native endpoint

Through the native Swell API, this operation is `GET /coupons` (base URL `https://api.swell.store`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-coupons.md) for the provider-specific parameters and requirements.

