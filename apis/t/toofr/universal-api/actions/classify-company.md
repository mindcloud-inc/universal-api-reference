# Toofr: Classify Company

Retrieves company classification details from Toofr.

```
POST https://connect.mindcloud.co/v2/universal/apps/toofr/actions/classify-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toofr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toofr/actions/classify-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/toofr/actions/classify-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyName` | string | yes | Company name to classify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agency": true,
      "category": "string",
      "companyName": "Ava Chen",
      "industry": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agency` | boolean |  |
| `category` | string |  |
| `companyName` | string |  |
| `industry` | string |  |

## Native endpoint

Through the native Toofr API, this operation is `GET /classify` (base URL `https://www.findemails.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/classify-company.md) for the provider-specific parameters and requirements.

