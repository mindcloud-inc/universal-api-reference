# Aspire: List Addresses



```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-addresses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-addresses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-addresses/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expand` | string | no |  |
| `filter` | string | no |  |
| `orderBy` | string | no |  |
| `select` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addressID": 1,
      "addressLine1": {},
      "addressLine2": {},
      "city": {},
      "createdByUserId": 1,
      "createdByUserName": "Ava Chen",
      "createdOn": "string",
      "lastModifiedByUserId": {},
      "lastModifiedByUserName": {},
      "lastModifiedOn": {},
      "stateProvinceCode": {},
      "zipCode": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addressID` | number |  |
| `addressLine1` | object |  |
| `addressLine2` | object |  |
| `city` | object |  |
| `createdByUserId` | number |  |
| `createdByUserName` | string |  |
| `createdOn` | string |  |
| `lastModifiedByUserId` | object |  |
| `lastModifiedByUserName` | object |  |
| `lastModifiedOn` | object |  |
| `stateProvinceCode` | object |  |
| `zipCode` | object |  |

## Native endpoint

Through the native Aspire API, this operation is `GET Addresses` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-addresses.md) for the provider-specific parameters and requirements.

