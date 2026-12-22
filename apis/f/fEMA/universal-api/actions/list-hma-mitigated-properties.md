# FEMA: List HMA Mitigated Properties

Retrieves HMA mitigated properties from FEMA.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-hma-mitigated-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-hma-mitigated-properties/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-hma-mitigated-properties/run', {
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
      "actualAmountPaid": 1,
      "city": "string",
      "county": "string",
      "damageCategory": "string",
      "disasterNumber": 1,
      "foundationType": "string",
      "id": "string",
      "numberOfProperties": 1,
      "programArea": "string",
      "programFy": 1,
      "projectIdentifier": "string",
      "propertyAction": "string",
      "propertyPartOfProject": "string",
      "region": 1,
      "state": "string",
      "stateNumberCode": "string",
      "structureType": "string",
      "typeOfResidency": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actualAmountPaid` | number |  |
| `city` | string |  |
| `county` | string |  |
| `damageCategory` | string |  |
| `disasterNumber` | number |  |
| `foundationType` | string |  |
| `id` | string |  |
| `numberOfProperties` | number |  |
| `programArea` | string |  |
| `programFy` | number |  |
| `projectIdentifier` | string |  |
| `propertyAction` | string |  |
| `propertyPartOfProject` | string |  |
| `region` | number |  |
| `state` | string |  |
| `stateNumberCode` | string |  |
| `structureType` | string |  |
| `typeOfResidency` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v4/HazardMitigationAssistanceMitigatedProperties` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-hma-mitigated-properties.md) for the provider-specific parameters and requirements.

