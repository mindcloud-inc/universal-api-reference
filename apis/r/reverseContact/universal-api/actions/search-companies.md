# Reverse Contact: Search Companies



```
POST https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/search-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reverse Contact `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/search-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/search-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyDomain` | string | no | Filter by company website domain, such as openai.com. |
| `companyName` | string | no | Filter by company name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyUpdateDate": "2026-05-07T12:00:00.000Z",
      "employeeCountRange": {
        "end": 1,
        "start": 1
      },
      "employeesCount": 1,
      "followersCount": 1,
      "industry": "string",
      "linkedinId": "https://example.com",
      "linkedinUrl": "https://example.com",
      "location": {
        "city": "string",
        "country": "string"
      },
      "name": "Ava Chen",
      "publicId": "string",
      "tagline": "string",
      "websiteUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyUpdateDate` | date |  |
| `employeeCountRange.end` | number |  |
| `employeeCountRange.start` | number |  |
| `employeesCount` | number |  |
| `followersCount` | number |  |
| `industry` | string |  |
| `linkedinId` | string |  |
| `linkedinUrl` | string |  |
| `location.city` | string |  |
| `location.country` | string |  |
| `name` | string |  |
| `publicId` | string |  |
| `tagline` | string |  |
| `websiteUrl` | string |  |

## Native endpoint

Through the native Reverse Contact API, this operation is `POST /v2/search/companies` (base URL `https://api.reversecontact.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-companies.md) for the provider-specific parameters and requirements.

