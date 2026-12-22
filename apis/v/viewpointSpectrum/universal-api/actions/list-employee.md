# Viewpoint Spectrum: List Employee



```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/list-employee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Spectrum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/list-employee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/list-employee/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "Address_1": "string",
      "Address_2": "string",
      "City": "string",
      "Company_Code": "string",
      "Customer_Code": "string",
      "Email1": "ava@example.com",
      "Error_Code": {},
      "Error_Column": {},
      "Error_Description": {},
      "First_Name": "Ava",
      "Last_Name": "Chen",
      "Name": "Ava Chen",
      "Phone_Number": {},
      "Price_Level_Material": {},
      "State": "string",
      "Status": "string",
      "Taxable_Flag": {},
      "Zip_Code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Address_1` | string |  |
| `Address_2` | string |  |
| `City` | string |  |
| `Company_Code` | string |  |
| `Customer_Code` | string |  |
| `Email1` | string |  |
| `Error_Code` | object |  |
| `Error_Column` | object |  |
| `Error_Description` | object |  |
| `First_Name` | string |  |
| `Last_Name` | string |  |
| `Name` | string |  |
| `Phone_Number` | object |  |
| `Price_Level_Material` | object |  |
| `State` | string |  |
| `Status` | string |  |
| `Taxable_Flag` | object |  |
| `Zip_Code` | string |  |

## Native endpoint

Through the native Viewpoint Spectrum API, this operation is `POST ws/GetEmployee.jws` (base URL `{{credentials.url}}:8482/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-employee.md) for the provider-specific parameters and requirements.

