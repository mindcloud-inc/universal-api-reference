# Microsoft Power BI: Get Dataset in Workspace



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-dataset-in-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Power BI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-dataset-in-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string",
    "datasetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftPowerBI/actions/get-dataset-in-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string",
      "datasetId": "string"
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
| `datasetId` | string | yes | The dataset ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addRowsAPIEnabled": true,
      "configuredBy": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "createReportEmbedURL": "https://example.com",
      "description": "string",
      "id": "string",
      "isEffectiveIdentityRequired": true,
      "isEffectiveIdentityRolesRequired": true,
      "isOnPremGatewayRequired": true,
      "isRefreshable": true,
      "name": "Ava Chen",
      "qnaEmbedURL": "https://example.com",
      "targetStorageMode": "string",
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addRowsAPIEnabled` | boolean | Whether adding rows through the API is enabled. |
| `configuredBy` | string | The dataset owner. |
| `createdDate` | date | The dataset creation date and time. |
| `createReportEmbedURL` | string | The create report embed URL. |
| `description` | string | The dataset description. |
| `id` | string | The dataset ID. |
| `isEffectiveIdentityRequired` | boolean | Whether an effective identity is required. |
| `isEffectiveIdentityRolesRequired` | boolean | Whether identity roles are required. |
| `isOnPremGatewayRequired` | boolean | Whether an on-premises gateway is required. |
| `isRefreshable` | boolean | Whether the dataset is refreshable. |
| `name` | string | The dataset name. |
| `qnaEmbedURL` | string | The dataset Q&A embed URL. |
| `targetStorageMode` | string | The target storage mode. |
| `webUrl` | string | The dataset web URL. |

## Native endpoint

Through the native Microsoft Power BI API, this operation is `GET groups/[:groupId]/datasets/[:datasetId]` (base URL `https://api.powerbi.com/v1.0/myorg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dataset-in-workspace.md) for the provider-specific parameters and requirements.

