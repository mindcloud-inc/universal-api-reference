# People Data Labs: Bulk Enrich Companies



```
POST https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/bulk-enrich-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a People Data Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/bulk-enrich-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requests": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/bulk-enrich-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requests": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requests` | list<object> | yes | Array of 1-100 request objects, each containing a params object for one company enrichment call. |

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
      "likelihood": 1,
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
      "status": 1,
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
| `likelihood` | number |  |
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
| `status` | number |  |
| `summary` | string |  |
| `tags[]` | array<string> |  |
| `totalFundingRaised` | number |  |
| `twitterUrl` | string |  |
| `type` | string |  |
| `website` | string |  |

## Native endpoint

Through the native People Data Labs API, this operation is `POST /company/enrich/bulk` (base URL `https://api.peopledatalabs.com/v5`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-enrich-companies.md) for the provider-specific parameters and requirements.

