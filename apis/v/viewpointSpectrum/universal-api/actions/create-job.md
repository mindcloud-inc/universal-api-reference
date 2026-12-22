# Viewpoint Spectrum: Create Job



```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/create-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Spectrum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/create-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/create-job/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `Address_1` | string | no |  |
| `Address_2` | string | no |  |
| `City` | string | no |  |
| `Contract_Number` | string | no |  |
| `Create_Date` | string | no |  |
| `Customer_Code` | string | no |  |
| `Division` | string | no |  |
| `Estimator` | string | no |  |
| `Fax_Phone` | string | no |  |
| `Job_Description` | string | no |  |
| `Job_Number` | string | no |  |
| `Job_Site_Phone` | string | no |  |
| `Job_Type` | string | no |  |
| `Original_Contract` | string | no |  |
| `Phone` | string | no |  |
| `Project_Manager` | string | no |  |
| `Standard_Phase_Category` | string | no |  |
| `State` | string | no |  |
| `Superintendent` | string | no |  |
| `WO_Site` | string | no |  |
| `Zip_Code` | string | no |  |
| `Tax_Class_Code` | string | no |  |
| `Taxable_Flag` | string | no |  |
| `Total_Units` | string | no |  |
| `Unit_of_Measure` | string | no |  |
| `Certified_Flag` | string | no |  |
| `Work_Comp_Code` | string | no |  |
| `Wage_Rate_Level` | string | no |  |
| `Price_Method_Code` | string | no |  |
| `Est_Start_Date` | string | no |  |
| `Est_Complete_Date` | string | no |  |
| `Start_Date` | string | no |  |
| `Complete_Date` | string | no |  |
| `Work_State_Tax_Code` | string | no |  |
| `Cost_Center` | string | no |  |
| `Status_Code` | string | no |  |
| `Master_Job` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewpoint Spectrum API returns.

## Native endpoint

Through the native Viewpoint Spectrum API, this operation is `POST ws/AddJob` (base URL `{{credentials.url}}:8482/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-job.md) for the provider-specific parameters and requirements.

