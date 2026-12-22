# Qlik: Update App

Updates an existing app in Qlik.

```
POST https://connect.mindcloud.co/v2/universal/apps/qlik/actions/update-app/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qlik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qlik/actions/update-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "65b8f2a1f4b0c2d3e4f56789"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qlik/actions/update-app/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "65b8f2a1f4b0c2d3e4f56789"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Qlik app ID. Example: `65b8f2a1f4b0c2d3e4f56789`. |
| `attributes.name` | string | no | Updated Qlik app name. Example: `Updated Sales Dashboard`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "id": "string",
        "modifiedDate": "2026-05-07T12:00:00.000Z",
        "name": "Ava Chen",
        "owner": "string"
      },
      "privileges": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.id` | string |  |
| `attributes.modifiedDate` | date |  |
| `attributes.name` | string |  |
| `attributes.owner` | string |  |
| `privileges[]` | array<string> |  |

## Native endpoint

Through the native Qlik API, this operation is `PUT /api/v1/apps/:appId` (base URL `https://{{credentials.tenantHost}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-app.md) for the provider-specific parameters and requirements.

