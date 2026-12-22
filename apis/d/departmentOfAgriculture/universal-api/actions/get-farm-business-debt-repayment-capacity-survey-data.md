# Department of Agriculture: Get Farm Business Debt Repayment Capacity Survey Data

Retrieves Farm Business Debt Repayment Capacity survey data from Department of Agriculture.

```
POST https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/get-farm-business-debt-repayment-capacity-survey-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Department of Agriculture `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/get-farm-business-debt-repayment-capacity-survey-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "year": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/get-farm-business-debt-repayment-capacity-survey-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "year": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `year` | number | yes | ARMS survey year. |
| `variable` | string | no | Optional ARMS variable abbreviation. |
| `state` | string | no | Optional state filter. |
| `farmType` | string | no | Optional farm type filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "categoryValue": "string",
      "estimate": 1,
      "farmType": "string",
      "fips_St": "string",
      "median": 1,
      "report_Num": 1,
      "reportName": "Ava Chen",
      "rse": 1,
      "stat_Year": 1,
      "stateName": "Ava Chen",
      "statistic": "string",
      "variableId": "string",
      "variableName": "Ava Chen",
      "variableUnit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `categoryValue` | string |  |
| `estimate` | number |  |
| `farmType` | string |  |
| `fips_St` | string |  |
| `median` | number |  |
| `report_Num` | number |  |
| `reportName` | string |  |
| `rse` | number |  |
| `stat_Year` | number |  |
| `stateName` | string |  |
| `statistic` | string |  |
| `variableId` | string |  |
| `variableName` | string |  |
| `variableUnit` | string |  |

## Native endpoint

Through the native Department of Agriculture API, this operation is `GET /arms/surveydata` (base URL `https://api.ers.usda.gov/data`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-farm-business-debt-repayment-capacity-survey-data.md) for the provider-specific parameters and requirements.

