# People Data Labs: Search Companies



```
POST https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/search-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a People Data Labs `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/search-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sql": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/search-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sql": "string"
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
| `sql` | string | yes | People Data Labs company search SQL clause in the form SELECT * FROM company WHERE ... |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliatedProfiles": [
        [
          "string"
        ]
      ],
      "alternativeDomains": [
        [
          "string"
        ]
      ],
      "alternativeNames": [
        [
          "Ava Chen"
        ]
      ],
      "datasetVersion": "string",
      "displayName": "Ava Chen",
      "employeeCount": 1,
      "facebookUrl": "https://example.com",
      "founded": 1,
      "fundingStages": [
        [
          "string"
        ]
      ],
      "headline": "string",
      "id": "string",
      "industry": "string",
      "industryV2": "string",
      "lastFundingDate": "2026-05-07T12:00:00.000Z",
      "latestFundingStage": "string",
      "linkedinId": "https://example.com",
      "linkedinSlug": "https://example.com",
      "linkedinUrl": "https://example.com",
      "location": {
        "addressLine2": "string",
        "continent": "string",
        "country": "string",
        "geo": "string",
        "locality": "string",
        "metro": "string",
        "name": "Ava Chen",
        "postalCode": "string",
        "region": "string",
        "streetAddress": "string"
      },
      "name": "Ava Chen",
      "numberFundingRounds": 1,
      "profiles": [
        [
          "string"
        ]
      ],
      "size": "string",
      "summary": "string",
      "tags": [
        [
          "string"
        ]
      ],
      "totalFundingRaised": 1,
      "twitterUrl": "https://example.com",
      "type": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliatedProfiles[]` | array<string> |  |
| `alternativeDomains[]` | array<string> |  |
| `alternativeNames[]` | array<string> |  |
| `datasetVersion` | string |  |
| `displayName` | string |  |
| `employeeCount` | number |  |
| `facebookUrl` | string |  |
| `founded` | number |  |
| `fundingStages[]` | array<string> |  |
| `headline` | string |  |
| `id` | string |  |
| `industry` | string |  |
| `industryV2` | string |  |
| `lastFundingDate` | date |  |
| `latestFundingStage` | string |  |
| `linkedinId` | string |  |
| `linkedinSlug` | string |  |
| `linkedinUrl` | string |  |
| `location.addressLine2` | string |  |
| `location.continent` | string |  |
| `location.country` | string |  |
| `location.geo` | string |  |
| `location.locality` | string |  |
| `location.metro` | string |  |
| `location.name` | string |  |
| `location.postalCode` | string |  |
| `location.region` | string |  |
| `location.streetAddress` | string |  |
| `name` | string |  |
| `numberFundingRounds` | number |  |
| `profiles[]` | array<string> |  |
| `size` | string |  |
| `summary` | string |  |
| `tags[]` | array<string> |  |
| `totalFundingRaised` | number |  |
| `twitterUrl` | string |  |
| `type` | string |  |
| `website` | string |  |

## Native endpoint

Through the native People Data Labs API, this operation is `GET /company/search` (base URL `https://api.peopledatalabs.com/v5`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-companies.md) for the provider-specific parameters and requirements.

