# Klipfolio: Get Klip

Retrieves a Klip from Klipfolio by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/klipfolio/actions/get-klip/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Klipfolio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/klipfolio/actions/get-klip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/klipfolio/actions/get-klip/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `klipId` | string | no | The Klipfolio klip ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": "string",
      "created_by": "string",
      "date_created": "string",
      "description": "string",
      "id": "string",
      "last_updated": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string |  |
| `created_by` | string |  |
| `date_created` | string |  |
| `description` | string |  |
| `id` | string |  |
| `last_updated` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Klipfolio API, this operation is `GET /klips/:klipId` (base URL `https://app.klipfolio.com/api/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-klip.md) for the provider-specific parameters and requirements.

