# Piloterr: Find Professional Email



```
POST https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/find-professional-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Piloterr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/find-professional-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/find-professional-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyDomain` | string | no | Company domain for the email lookup. |
| `companyName` | string | no | Company name for the email lookup. |
| `query` | string | yes | Full name of the person whose professional email you want to find. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confidence": 1,
      "email": "ava@example.com",
      "source": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confidence` | number |  |
| `email` | string |  |
| `source` | string |  |

## Native endpoint

Through the native Piloterr API, this operation is `GET /email/finder` (base URL `https://api.piloterr.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-professional-email.md) for the provider-specific parameters and requirements.

