# Department of Agriculture: Get ARMS Survey Data

Retrieves ARMS survey data from Department of Agriculture.

```
POST https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/get-arms-survey-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Department of Agriculture `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/get-arms-survey-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "year": 1,
    "report": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/departmentOfAgriculture/actions/get-arms-survey-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "year": 1,
      "report": "string"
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
| `report` | string | yes | ARMS report number or report name. |
| `variable` | string | no | ARMS variable abbreviation such as `kount`. |
| `state` | string | no | State code/name; provider defaults to all survey states. |
| `farmType` | string | no | Farm type filter; provider defaults to All Farms. |
| `category` | string | no | Primary ARMS category abbreviation or name. |
| `categoryValue` | string | no | Primary category value; provider defaults to Total when category is used. |
| `category2` | string | no | Secondary ARMS category abbreviation or name. |
| `category2Value` | string | no | Secondary category value; provider defaults to Total when category2 is used. |
| `subReport` | number | no | Optional ARMS sub-report ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "category2": "string",
      "category2Value": "string",
      "categoryValue": "string",
      "dec_Disp": 1,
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
      "unreliable_Est": 1,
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
| `category` | string | Primary category. |
| `category2` | string | Secondary category. |
| `category2Value` | string | Secondary category value. |
| `categoryValue` | string | Primary category value. |
| `dec_Disp` | number | Decimal display precision. |
| `estimate` | number | Estimated value. |
| `farmType` | string | Farm type. |
| `fips_St` | string | State FIPS code. |
| `median` | number | Median value, when supplied. |
| `report_Num` | number | Report number. |
| `reportName` | string | Report name. |
| `rse` | number | Relative standard error. |
| `stat_Year` | number | Survey year. |
| `stateName` | string | State name. |
| `statistic` | string | Statistic label. |
| `unreliable_Est` | number | Provider unreliable-estimate flag. |
| `variableId` | string | Variable abbreviation. |
| `variableName` | string | Variable display name. |
| `variableUnit` | string | Variable unit. |

## Native endpoint

Through the native Department of Agriculture API, this operation is `GET /arms/surveydata` (base URL `https://api.ers.usda.gov/data`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-arms-survey-data.md) for the provider-specific parameters and requirements.

