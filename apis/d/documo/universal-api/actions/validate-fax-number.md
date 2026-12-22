# Documo: Validate Fax Number

Validates a fax number in Documo.

```
POST https://connect.mindcloud.co/v2/universal/apps/documo/actions/validate-fax-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documo/actions/validate-fax-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "number": "string",
    "country": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documo/actions/validate-fax-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "number": "string",
      "country": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `number` | string | yes | The fax number to validate. |
| `country` | string | yes | The alpha-2 country code for the number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isValid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isValid` | boolean |  |

## Native endpoint

Through the native Documo API, this operation is `GET /v1/numbers/validate` (base URL `https://api.documo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-fax-number.md) for the provider-specific parameters and requirements.

