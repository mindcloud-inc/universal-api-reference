# UKG Pro: Get Platform Configuration Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/ukgPro/actions/get-platform-configuration-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UKG Pro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ukgPro/actions/get-platform-configuration-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ukgPro/actions/get-platform-configuration-fields/run', {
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
| `className` | string | no | Default: `Employee`. |
| `fields` | string | no | Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "className": "Ava Chen",
      "fieldRows": [
        {
          "fieldName": "Ava Chen",
          "fieldValue": "string"
        }
      ],
      "keyName": "Ava Chen",
      "keyValue": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `className` | string |  |
| `fieldRows[].fieldName` | string |  |
| `fieldRows[].fieldValue` | string |  |
| `keyName` | string |  |
| `keyValue` | string |  |

## Native endpoint

Through the native UKG Pro API, this operation is `GET personnel/v1/platform-configuration-fields/class-name/:className` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-platform-configuration-fields.md) for the provider-specific parameters and requirements.

