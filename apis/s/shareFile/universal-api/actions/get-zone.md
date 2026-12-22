# ShareFile: Get Zone



```
POST https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-zone/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShareFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-zone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-zone/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ShareFile zone identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "HeartBeatTolerance": 1,
      "Id": "string",
      "IsHIPAAZone": true,
      "IsMultiTenant": true,
      "Name": "Ava Chen",
      "odata": {
        "metadata": "string",
        "type": "string"
      },
      "url": "https://example.com",
      "Version": "string",
      "ZoneServices": "string",
      "ZoneType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `HeartBeatTolerance` | number | The zone heartbeat tolerance. |
| `Id` | string | The ShareFile zone identifier. |
| `IsHIPAAZone` | boolean | Whether the zone is HIPAA-enabled. |
| `IsMultiTenant` | boolean | Whether the zone is multi-tenant. |
| `Name` | string | The ShareFile zone name. |
| `odata.metadata` | string | The OData metadata URL for the returned zone. |
| `odata.type` | string | The OData type for the returned zone. |
| `url` | string | The API URL for the returned zone. |
| `Version` | string | The zone version. |
| `ZoneServices` | string | The enabled services for the zone. |
| `ZoneType` | string | The ShareFile zone type. |

## Native endpoint

Through the native ShareFile API, this operation is `GET /Zones({{id}})` (base URL `https://{{credentials.accessTokenRequest.subdomain}}.{{credentials.accessTokenRequest.apicp}}/sf/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-zone.md) for the provider-specific parameters and requirements.

