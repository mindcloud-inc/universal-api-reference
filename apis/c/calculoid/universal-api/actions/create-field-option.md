# Calculoid: Create Field Option



```
POST https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/create-field-option/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calculoid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/create-field-option/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fieldId": "F12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/create-field-option/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fieldId": "F12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fieldId` | string | yes | Calculoid field ID to add an option to. Default: `0`. Example: `F12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alerts": [
        {
          "msg": "string",
          "type": "string"
        }
      ],
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alerts[].msg` | string |  |
| `alerts[].type` | string |  |
| `id` | number |  |

## Native endpoint

Through the native Calculoid API, this operation is `POST /option/create` (base URL `https://api.calculoid.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-field-option.md) for the provider-specific parameters and requirements.

