# Microsoft Power BI: Refresh Dataset in Workspace



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/refresh-dataset-in-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/refresh-dataset-in-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "f089354e-8366-4e18-aea3-4cb4a3a50b48",
    "datasetId": "cfafbeb1-8037-4d0c-896e-a46fb27ff229"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/refresh-dataset-in-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "f089354e-8366-4e18-aea3-4cb4a3a50b48",
      "datasetId": "cfafbeb1-8037-4d0c-896e-a46fb27ff229"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The Power BI workspace ID. Example: `f089354e-8366-4e18-aea3-4cb4a3a50b48`. |
| `datasetId` | string | yes | The Power BI dataset ID. Example: `cfafbeb1-8037-4d0c-896e-a46fb27ff229`. |
| `notifyOption` | list | no | Mail notification option for the refresh request. One of: `0`, `1`, `2`. Default: `MailOnFailure`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Power BI API returns.

## Native endpoint

Through the native Microsoft Power BI API, this operation is `POST groups/[:groupId]/datasets/[:datasetId]/refreshes` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/refresh-dataset-in-workspace.md) for the provider-specific parameters and requirements.

