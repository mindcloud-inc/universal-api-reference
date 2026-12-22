# World Health Organization: List Region Countries

Retrieves region-country mappings from the World Health Organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/list-region-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a World Health Organization `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/list-region-countries/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/list-region-countries/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `odataFilter` | string | no | Optional OData $filter expression, for example RegionCode eq 'AMR' or CountryCode eq 'BRA'. Example: `CountryCode eq 'BRA'`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CountryCode": "string",
      "CountryName": "Ava Chen",
      "Language": "string",
      "RegionCode": "string",
      "RegionName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CountryCode` | string |  |
| `CountryName` | string |  |
| `Language` | string |  |
| `RegionCode` | string |  |
| `RegionName` | string |  |

## Native endpoint

Through the native World Health Organization API, this operation is `GET /RegionCountry` (base URL `https://ghoapi.azureedge.net/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-region-countries.md) for the provider-specific parameters and requirements.

