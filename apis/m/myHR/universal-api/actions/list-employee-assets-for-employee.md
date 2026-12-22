# MyHR: List Employee Assets For Employee



```
POST https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employee-assets-for-employee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employee-assets-for-employee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "employeePid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employee-assets-for-employee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "employeePid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employeePid` | string | yes | The employee PID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyAsset": {
        "companyAssetCategory": {
          "dateCreation": "string",
          "dateLastAction": "string",
          "label": "string",
          "object": "string",
          "pid": "string"
        },
        "dateCreation": "string",
        "dateLastAction": "string",
        "expirationDate": "string",
        "identifier": "string",
        "label": "string",
        "object": "string",
        "pid": "string"
      },
      "dateCreation": "string",
      "dateLastAction": "string",
      "dateLastUpdate": "string",
      "hasBeenRestituted": true,
      "object": "string",
      "pid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyAsset.companyAssetCategory.dateCreation` | string |  |
| `companyAsset.companyAssetCategory.dateLastAction` | string |  |
| `companyAsset.companyAssetCategory.label` | string |  |
| `companyAsset.companyAssetCategory.object` | string |  |
| `companyAsset.companyAssetCategory.pid` | string |  |
| `companyAsset.dateCreation` | string |  |
| `companyAsset.dateLastAction` | string |  |
| `companyAsset.expirationDate` | string |  |
| `companyAsset.identifier` | string |  |
| `companyAsset.label` | string |  |
| `companyAsset.object` | string |  |
| `companyAsset.pid` | string |  |
| `dateCreation` | string |  |
| `dateLastAction` | string |  |
| `dateLastUpdate` | string |  |
| `hasBeenRestituted` | boolean |  |
| `object` | string |  |
| `pid` | string |  |

## Native endpoint

Through the native MyHR API, this operation is `GET /employees/:employee_pid/employee_assets` (base URL `https://mindcloud.myhr.lu/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-employee-assets-for-employee.md) for the provider-specific parameters and requirements.

