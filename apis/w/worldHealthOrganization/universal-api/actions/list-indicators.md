# World Health Organization: List Indicators

Retrieves indicators from the World Health Organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/list-indicators/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a World Health Organization `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/list-indicators/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldHealthOrganization/actions/list-indicators/run', {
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
| `odataFilter` | string | no | Optional OData $filter expression, for example contains(IndicatorName,'Household') or IndicatorCode eq 'WHOSIS_000001'. Example: `contains(IndicatorName,'Household')`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "IndicatorCode": "string",
      "IndicatorName": "Ava Chen",
      "Language": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `IndicatorCode` | string |  |
| `IndicatorName` | string |  |
| `Language` | string |  |

## Native endpoint

Through the native World Health Organization API, this operation is `GET /Indicator` (base URL `https://ghoapi.azureedge.net/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-indicators.md) for the provider-specific parameters and requirements.

