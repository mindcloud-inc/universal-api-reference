# Polycom: Search Zoom Devices

Searches Poly Lens devices whose active application is Zoom.

```
POST https://connect.mindcloud.co/v2/universal/apps/polycom/actions/search-zoom-devices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Polycom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/polycom/actions/search-zoom-devices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.params.sort.fields[0].name": "id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/polycom/actions/search-zoom-devices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.params.sort.fields[0].name": "id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.params.pageSize` | number | no | Maximum number of devices to return. Default: `10`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.params.sort.fields[0].name` | string | yes | Sort field name. Default: `id`. |
| `variables.params.nextToken` | string | no | Opaque token for the next page of results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeApplicationName": "Ava Chen",
      "activeApplicationVersion": "string",
      "connected": true,
      "connections": [
        {
          "connected": true,
          "id": "string",
          "name": "Ava Chen"
        }
      ],
      "hardwareModel": "string",
      "id": "string",
      "name": "Ava Chen",
      "room": {
        "floor": "string",
        "name": "Ava Chen"
      },
      "serialNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeApplicationName` | string |  |
| `activeApplicationVersion` | string |  |
| `connected` | boolean |  |
| `connections[].connected` | boolean |  |
| `connections[].id` | string |  |
| `connections[].name` | string |  |
| `hardwareModel` | string |  |
| `id` | string |  |
| `name` | string |  |
| `room.floor` | string |  |
| `room.name` | string |  |
| `serialNumber` | string |  |

## Native endpoint

Through the native Polycom API, this operation is `POST /graphql` (base URL `https://api.silica-prod01.io.lens.poly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-zoom-devices.md) for the provider-specific parameters and requirements.

