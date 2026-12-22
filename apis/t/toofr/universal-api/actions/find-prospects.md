# Toofr: Find Prospects

Finds prospects in Toofr by title or company.

```
POST https://connect.mindcloud.co/v2/universal/apps/toofr/actions/find-prospects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toofr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toofr/actions/find-prospects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyName": "Ava Chen",
    "count": 1,
    "title": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/toofr/actions/find-prospects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyName": "Ava Chen",
      "count": 1,
      "title": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyName` | string | yes | Company name to search prospects for. |
| `count` | number | yes | Number of prospects to return. |
| `title` | string | yes | Prospect job title to search for. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Optional provider page number. |
| `tld` | string | no | Optional company top-level domain filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": "string",
      "confidence": 1,
      "email_address": "ava@example.com",
      "first_name": "Ava",
      "last_name": "Chen",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string |  |
| `confidence` | number |  |
| `email_address` | string |  |
| `first_name` | string |  |
| `last_name` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Toofr API, this operation is `GET /prospect` (base URL `https://www.findemails.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-prospects.md) for the provider-specific parameters and requirements.

