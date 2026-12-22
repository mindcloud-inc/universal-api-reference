# File (CSV, JSON, Excel, Feather, Parquet): Build HTTPS File Config

Creates an HTTPS file source configuration.

```
POST https://connect.mindcloud.co/v2/universal/apps/fileCSVJSONExcelFeatherParquet/actions/build-https-file-config/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a File (CSV, JSON, Excel, Feather, Parquet) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fileCSVJSONExcelFeatherParquet/actions/build-https-file-config/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fileCSVJSONExcelFeatherParquet/actions/build-https-file-config/run', {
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
      "dockerImageTag": "string",
      "dockerRepository": "string",
      "documentationUrl": "https://example.com",
      "name": "Ava Chen",
      "releaseStage": "string",
      "sourceDefinitionId": "string",
      "sourceType": "string",
      "spec": {},
      "supportLevel": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dockerImageTag` | string | Connector Docker image tag. |
| `dockerRepository` | string | Airbyte Docker repository. |
| `documentationUrl` | string | Connector documentation URL. |
| `name` | string | Connector display name. |
| `releaseStage` | string | Connector release stage. |
| `sourceDefinitionId` | string | Airbyte source definition ID. |
| `sourceType` | string | Connector source type. |
| `spec` | object | Airbyte source connection specification. |
| `supportLevel` | string | Connector support level. |

## Native endpoint

Through the native File (CSV, JSON, Excel, Feather, Parquet) API, this operation is `GET /oss_registry.json` (base URL `https://connectors.airbyte.com/files/registries/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/build-https-file-config.md) for the provider-specific parameters and requirements.

