# Microsoft Dynamics 365: Create WBS Draft Entity



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365/actions/create-wbs-draft-entity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365/actions/create-wbs-draft-entity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365/actions/create-wbs-draft-entity/run', {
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
| `Duration` | number | no |  |
| `Effort` | number | no |  |
| `WBSId` | string | no |  |
| `dataAreaId` | string | no |  |
| `ProjectId` | string | no |  |
| `Task` | string | no |  |
| `ActivityStatus` | string | no |  |
| `IsCategoryMandatory` | string | no |  |
| `Note` | string | no |  |
| `Category` | string | no |  |
| `IsTaskMandatory` | string | no |  |
| `NumberOfResources` | number | no |  |
| `TaskPriority` | string | no |  |
| `StartDate` | string | no |  |
| `EndDate` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Dynamics 365 API returns.

## Native endpoint

Through the native Microsoft Dynamics 365 API, this operation is `POST ProjectWBSDrafts` (base URL `{{credentials.baseURL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-wbs-draft-entity.md) for the provider-specific parameters and requirements.

