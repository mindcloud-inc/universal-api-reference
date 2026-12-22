# NobelSMS: Get Tag

Retrieves a tag from NobelSMS by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/get-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NobelSMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/get-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/get-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Tag ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "create_date": "string",
      "id": 1,
      "is_default": 1,
      "name": "Ava Chen",
      "type": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `create_date` | string |  |
| `id` | number |  |
| `is_default` | number |  |
| `name` | string |  |
| `type` | number |  |

## Native endpoint

Through the native NobelSMS API, this operation is `GET /tag/:id` (base URL `https://api.nobelsms.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tag.md) for the provider-specific parameters and requirements.

