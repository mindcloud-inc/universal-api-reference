# Reverse Contact: Search Persons



```
POST https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/search-persons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reverse Contact `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/search-persons/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/search-persons/run', {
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
| `currentCompanyName` | string | no | Filter by the person's current company name. |
| `currentPositionTitle` | string | no | Filter by the person's current job title. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentCompanyLinkedinId": "https://example.com",
      "currentCompanyName": "Ava Chen",
      "currentPositionTitle": "string",
      "firstName": "Ava",
      "headline": "string",
      "lastName": "Chen",
      "linkedinUrl": "https://example.com",
      "publicId": "string",
      "updateDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentCompanyLinkedinId` | string |  |
| `currentCompanyName` | string |  |
| `currentPositionTitle` | string |  |
| `firstName` | string |  |
| `headline` | string |  |
| `lastName` | string |  |
| `linkedinUrl` | string |  |
| `publicId` | string |  |
| `updateDate` | date |  |

## Native endpoint

Through the native Reverse Contact API, this operation is `POST /v2/search/persons` (base URL `https://api.reversecontact.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-persons.md) for the provider-specific parameters and requirements.

