# Sage Intacct: Query Object Sum



```
POST https://connect.mindcloud.co/v2/universal/apps/intacct/actions/query-object-sum/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sage Intacct `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intacct/actions/query-object-sum/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields[]": [
      "string"
    ]
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intacct/actions/query-object-sum/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fields[]": ["string"]
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter[].filterfield` | string | no |  |
| `object` | string | no |  |
| `options[].caseinsensitive` | boolean | no |  |
| `fields[]` | array<string> | yes |  |
| `filter[].filtertype` | list<string> | no | One of: `equalto`, `greaterthan`, `greaterthanorequalto`, `isnotnull`, `isnull`, `lessthan`, `lessthanorequalto`, `notequalto`. |
| `options[].showprivate` | boolean | no | In a multi-entity company, set the `showprivate` element to `true` to query data in private entities. |
| `filter[]` | array<object> | no |  |
| `filter[].filtervalue` | string | no |  |
| `docparid` | string | no |  |
| `entityID` | string | no |  |
| `options[]` | array | no |  |
| `orderBy` | string | no |  |
| `sumField` | string | no | Return the sum of the fields. The fields in the select element are used to group the results. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Sage Intacct API returns.

## Native endpoint

Through the native Sage Intacct API, this operation is `POST` (base URL `https://api.intacct.com/ia/xml/xmlgw.phtml`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/query-object-sum.md) for the provider-specific parameters and requirements.

