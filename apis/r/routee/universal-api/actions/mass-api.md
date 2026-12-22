# Routee: Mass API

Creates a mass data request in Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/mass-api/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/mass-api/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data[]": [
      {}
    ],
    "uuid": "string",
    "name": "Ava Chen",
    "description": "string",
    "object[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/mass-api/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data[]": [{}],
      "uuid": "string",
      "name": "Ava Chen",
      "description": "string",
      "object[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data[]` | array<object> | yes | Array of objects with data from DB |
| `uuid` | string | yes | authorization UUID ( Generated from WayMore authorization endpoint and will be provided after contact with the Tech Department) |
| `name` | string | yes | Name of the data sent e.g. Customers, Subscribers etc |
| `description` | string | yes | A short description of the data sent |
| `object[]` | array<object> | yes | Array of objects and each object contains the data of the same type e.g. customers |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native Routee API, this operation is `POST /data` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/mass-api.md) for the provider-specific parameters and requirements.

