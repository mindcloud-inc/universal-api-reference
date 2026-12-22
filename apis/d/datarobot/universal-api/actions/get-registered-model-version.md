# Datarobot: Get Registered Model Version

Retrieves details for a registered model version from Datarobot.

```
POST https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/get-registered-model-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datarobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/get-registered-model-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "registeredModelId": "string",
    "versionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/get-registered-model-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "registeredModelId": "string",
      "versionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `registeredModelId` | string | yes |  |
| `versionId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeDeploymentCount": 1,
      "buildStatus": "string",
      "id": "string",
      "isArchived": true,
      "isDeprecated": true,
      "modelExecutionType": "string",
      "modelId": "string",
      "name": "Ava Chen",
      "registeredModelId": "string",
      "registeredModelVersion": 1,
      "stage": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeDeploymentCount` | number |  |
| `buildStatus` | string |  |
| `id` | string |  |
| `isArchived` | boolean |  |
| `isDeprecated` | boolean |  |
| `modelExecutionType` | string |  |
| `modelId` | string |  |
| `name` | string |  |
| `registeredModelId` | string |  |
| `registeredModelVersion` | number |  |
| `stage` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Datarobot API, this operation is `GET /registeredModels/:registeredModelId/versions/:versionId/` (base URL `https://app.datarobot.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-registered-model-version.md) for the provider-specific parameters and requirements.

