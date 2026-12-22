# Jotform: Get Form Property

Retrieves a form property from Jotform.

```
POST https://connect.mindcloud.co/v2/universal/apps/jotform/actions/get-form-property/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jotform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jotform/actions/get-form-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "propertyKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jotform/actions/get-form-property/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "propertyKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | Form ID |
| `propertyKey` | string | yes | Property key |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeRedirect": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeRedirect` | string |  |

## Native endpoint

Through the native Jotform API, this operation is `GET /form/:formId/properties/:propertyKey` (base URL `https://api.jotform.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-property.md) for the provider-specific parameters and requirements.

