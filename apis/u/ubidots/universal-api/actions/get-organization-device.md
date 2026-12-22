# Ubidots: Get Organization Device



```
POST https://connect.mindcloud.co/v2/universal/apps/ubidots/actions/get-organization-device/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ubidots `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubidots/actions/get-organization-device/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationKey": "string",
    "deviceKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ubidots/actions/get-organization-device/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationKey": "string",
      "deviceKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationKey` | string | yes | The organization ID or key. |
| `deviceKey` | string | yes | The device ID or API label. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "isActive": true,
      "label": "string",
      "name": "Ava Chen",
      "organization": {},
      "properties": {},
      "tags": [
        "string"
      ],
      "url": "https://example.com",
      "variables": "string",
      "variablesNumber": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `description` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `label` | string |  |
| `name` | string |  |
| `organization` | object |  |
| `properties` | object |  |
| `tags` | array<string> |  |
| `url` | string |  |
| `variables` | string |  |
| `variablesNumber` | number |  |

## Native endpoint

Through the native Ubidots API, this operation is `GET /organizations/:organization_key/devices/:device_key/` (base URL `https://industrial.api.ubidots.com/api/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-device.md) for the provider-specific parameters and requirements.

