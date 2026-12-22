# Datarobot: Get Custom Model Version

Retrieves details for a custom model version from Datarobot.

```
POST https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/get-custom-model-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datarobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/get-custom-model-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customModelId": "string",
    "customModelVersionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/get-custom-model-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customModelId": "string",
      "customModelVersionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customModelId` | string | yes |  |
| `customModelVersionId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "customModelId": "string",
      "description": "string",
      "id": "string",
      "label": "string",
      "versionMajor": 1,
      "versionMinor": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `customModelId` | string |  |
| `description` | string |  |
| `id` | string |  |
| `label` | string |  |
| `versionMajor` | number |  |
| `versionMinor` | number |  |

## Native endpoint

Through the native Datarobot API, this operation is `GET /customModels/:customModelId/versions/:customModelVersionId/` (base URL `https://app.datarobot.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-custom-model-version.md) for the provider-specific parameters and requirements.

