# Rithum for Brands: List Profiles



```
POST https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/list-profiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rithum for Brands `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/list-profiles/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/list-profiles/run', {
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
      "accountName": "Ava Chen",
      "companyName": "Ava Chen",
      "currencyCode": "string",
      "defaultDistributionCenterID": 1,
      "id": 1,
      "timeZoneDescription": "string",
      "timeZoneRegion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountName` | string |  |
| `companyName` | string |  |
| `currencyCode` | string |  |
| `defaultDistributionCenterID` | number |  |
| `id` | number |  |
| `timeZoneDescription` | string |  |
| `timeZoneRegion` | string |  |

## Native endpoint

Through the native Rithum for Brands API, this operation is `GET Profiles` (base URL `https://api.channeladvisor.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-profiles.md) for the provider-specific parameters and requirements.

