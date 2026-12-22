# Acumatica: List Acumatica Endpoints

Retrieve the Acumatica ERP Endpoints and the build version.

```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-acumatica-erp-endpoints/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-acumatica-erp-endpoints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "unusedParam": "endpoints"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-acumatica-erp-endpoints/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "unusedParam": "endpoints"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `unusedParam` | list<string> | yes | Choose what data to retrieve in the response. Accepted values are 'version' (to retrieve the Acumatica ERP version) and 'endpoints' to retrieve the endpoints. One of: `endpoints`, `version`, `version_endpoints`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "endpoints": [
        {
          "href": "string",
          "name": "Ava Chen",
          "version": "string"
        }
      ],
      "version": {
        "acumaticaBuildVersion": "string",
        "databaseVersion": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endpoints[].href` | string |  |
| `endpoints[].name` | string |  |
| `endpoints[].version` | string |  |
| `version.acumaticaBuildVersion` | string |  |
| `version.databaseVersion` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-acumatica-erp-endpoints.md) for the provider-specific parameters and requirements.

