# Asset Infinity: List Departments

Retrieves departments from Asset Infinity.

```
POST https://connect.mindcloud.co/v2/universal/apps/assetInfinity/actions/list-departments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Asset Infinity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assetInfinity/actions/list-departments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assetInfinity/actions/list-departments/run', {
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
      "data": [
        {
          "appUserId": 1,
          "createdBy": "string",
          "createdDate": "2026-05-07T12:00:00.000Z",
          "departmentCode": "string",
          "isAction": true,
          "isPriorityDepartment": 1,
          "isSelected": 1,
          "locationId": "string",
          "projectId": 1,
          "projectName": "Ava Chen",
          "rowIndexNumber": 1
        }
      ],
      "isSuccess": true,
      "message": "string",
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].appUserId` | number |  |
| `data[].createdBy` | string |  |
| `data[].createdDate` | date |  |
| `data[].departmentCode` | string |  |
| `data[].isAction` | boolean |  |
| `data[].isPriorityDepartment` | number |  |
| `data[].isSelected` | number |  |
| `data[].locationId` | string |  |
| `data[].projectId` | number |  |
| `data[].projectName` | string |  |
| `data[].rowIndexNumber` | number |  |
| `isSuccess` | boolean |  |
| `message` | string |  |
| `statusCode` | number |  |

## Native endpoint

Through the native Asset Infinity API, this operation is `POST DepartmentList` (base URL `https://api.assetinfinity.io/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-departments.md) for the provider-specific parameters and requirements.

