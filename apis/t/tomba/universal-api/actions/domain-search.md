# Tomba: Domain Search

Finds contacts in Tomba by domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/tomba/actions/domain-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tomba `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tomba/actions/domain-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tomba/actions/domain-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    },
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
| `domain` | string | yes | Domain to search for company contacts. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `company` | string | no | Company name to search when a domain is not available. |
| `page` | number | no | Page number to retrieve. |
| `limit` | string | no | Maximum number of results to return. |
| `country` | string | no | Two-letter country code to narrow the search. |
| `department` | string | no | Department filter for returned contacts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emails": [
        {
          "email": "ava@example.com",
          "full_name": "ava@example.com",
          "position": "ava@example.com",
          "score": 1,
          "verification": {
            "status": "ava@example.com"
          }
        }
      ],
      "organization": {
        "company_size": "string",
        "location": {
          "country": "string"
        },
        "organization": "string",
        "website_url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emails[].email` | string |  |
| `emails[].full_name` | string |  |
| `emails[].position` | string |  |
| `emails[].score` | number |  |
| `emails[].verification.status` | string |  |
| `organization.company_size` | string |  |
| `organization.location.country` | string |  |
| `organization.organization` | string |  |
| `organization.website_url` | string |  |

## Native endpoint

Through the native Tomba API, this operation is `GET /domain-search` (base URL `https://api.tomba.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/domain-search.md) for the provider-specific parameters and requirements.

