# Microsoft Power BI: Put Dataset User In Group



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/datasets-put-dataset-user-in-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/datasets-put-dataset-user-in-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string",
    "datasetId": "string",
    "datasetUserAccessRight": "string",
    "identifier": "string",
    "principalType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/datasets-put-dataset-user-in-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string",
      "datasetId": "string",
      "datasetUserAccessRight": "string",
      "identifier": "string",
      "principalType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | The workspace ID |
| `datasetId` | string | yes | The dataset ID |
| `datasetUserAccessRight` | list | yes | The access rights to assign to the user for the dataset (permission level) |
| `identifier` | string | yes | For principal type User, provide the *UPN*. Otherwise provide the object ID of the principal. |
| `principalType` | list | yes | The principal type |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Power BI API returns.

## Native endpoint

Through the native Microsoft Power BI API, this operation is `PUT groups/[:groupId]/datasets/[:datasetId]/users` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/datasets-put-dataset-user-in-group.md) for the provider-specific parameters and requirements.

