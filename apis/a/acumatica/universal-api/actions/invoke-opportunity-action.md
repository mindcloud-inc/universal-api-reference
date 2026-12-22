# Acumatica: Invoke Opportunity Action



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/invoke-opportunity-action/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/invoke-opportunity-action/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webServiceEndpoint": "MindCloudIntegration",
    "endpointVersion": "1.0.0",
    "actionName": "CloseAsLost"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/invoke-opportunity-action/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webServiceEndpoint": "MindCloudIntegration",
      "endpointVersion": "1.0.0",
      "actionName": "CloseAsLost"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webServiceEndpoint` | string | yes | Name of the Acumatica web service endpoint. Example: `MindCloudIntegration`. |
| `endpointVersion` | string | yes | Version of the web service endpoint. Example: `1.0.0`. |
| `actionName` | string | yes | Name of the opportunity action to run. Example: `CloseAsLost`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether Acumatica accepted the operation. |

## Native endpoint

Through the native Acumatica API, this operation is `POST /entity/:webServiceEndpoint/:endpointVersion/Opportunity/:actionName` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/invoke-opportunity-action.md) for the provider-specific parameters and requirements.

