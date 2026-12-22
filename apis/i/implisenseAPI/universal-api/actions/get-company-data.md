# Implisense: Get Company Data

Retrieves company data from Implisense API.

```
POST https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Implisense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Implisense company identifier, for example DEVFCLQFW054. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "capital": "string",
      "city": "string",
      "email": "ava@example.com",
      "employees": {},
      "externalIds": {},
      "foundingDate": 1,
      "geo": {},
      "historicalNames": [
        "Ava Chen"
      ],
      "id": "string",
      "industries": {},
      "legalForm": "string",
      "name": "Ava Chen",
      "phone": "string",
      "profile": "string",
      "purpose": "string",
      "representation": "string",
      "size": {},
      "snippets": [
        {}
      ],
      "socialMedia": [
        {}
      ],
      "statutorySeat": "string",
      "street": "string",
      "timestamp": 1,
      "url": "https://example.com",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `capital` | string |  |
| `city` | string |  |
| `email` | string |  |
| `employees` | object |  |
| `externalIds` | object |  |
| `foundingDate` | number |  |
| `geo` | object |  |
| `historicalNames` | array<string> |  |
| `id` | string |  |
| `industries` | object |  |
| `legalForm` | string |  |
| `name` | string |  |
| `phone` | string |  |
| `profile` | string |  |
| `purpose` | string |  |
| `representation` | string |  |
| `size` | object |  |
| `snippets` | array<object> |  |
| `socialMedia` | array<object> |  |
| `statutorySeat` | string |  |
| `street` | string |  |
| `timestamp` | number |  |
| `url` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native Implisense API, this operation is `GET /companies/:id/data` (base URL `https://german-company-data.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-data.md) for the provider-specific parameters and requirements.

