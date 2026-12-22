# Microsoft Power BI: Get Workspace



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The workspace ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "capacityId": "string",
      "dataflowStorageId": "string",
      "defaultDatasetStorageFormat": "string",
      "id": "string",
      "isOnDedicatedCapacity": true,
      "isReadOnly": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capacityId` | string | The capacity ID. |
| `dataflowStorageId` | string | The Power BI dataflow storage account ID. |
| `defaultDatasetStorageFormat` | string | The default dataset storage format. |
| `id` | string | The workspace ID. |
| `isOnDedicatedCapacity` | boolean | Whether the workspace is assigned to dedicated capacity. |
| `isReadOnly` | boolean | Whether the workspace is read-only. |
| `name` | string | The workspace name. |

## Native endpoint

Through the native Microsoft Power BI API, this operation is `GET groups/[:groupId]` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace.md) for the provider-specific parameters and requirements.

