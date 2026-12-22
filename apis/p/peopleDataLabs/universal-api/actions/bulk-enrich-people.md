# People Data Labs: Bulk Enrich People



```
POST https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/bulk-enrich-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a People Data Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/bulk-enrich-people/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/bulk-enrich-people/run', {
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
| `requests` | list<object> | yes | Array of 1-100 request objects, each containing a params object for one person enrichment call. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countries": [
        [
          "string"
        ]
      ],
      "datasetVersion": "string",
      "education": [
        [
          {}
        ]
      ],
      "experience": [
        [
          {}
        ]
      ],
      "facebookUrl": "https://example.com",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": "string",
      "industry": "string",
      "interests": [
        [
          "string"
        ]
      ],
      "jobCompanyId": "string",
      "jobCompanyIndustryV2": "string",
      "jobCompanyLinkedinId": "https://example.com",
      "jobCompanyLinkedinUrl": "https://example.com",
      "jobCompanyName": "Ava Chen",
      "jobCompanySize": "string",
      "jobCompanyWebsite": "string",
      "jobLastChanged": "2026-05-07T12:00:00.000Z",
      "jobLastVerified": "2026-05-07T12:00:00.000Z",
      "jobStartDate": "string",
      "jobTitle": "string",
      "jobTitleClass": "string",
      "jobTitleLevels": [
        [
          "string"
        ]
      ],
      "jobTitleRole": "string",
      "jobTitleSubRole": "string",
      "lastName": "Chen",
      "linkedinId": "https://example.com",
      "linkedinUrl": "https://example.com",
      "linkedinUsername": "https://example.com",
      "locationContinent": "string",
      "locationCountry": "string",
      "profiles": [
        [
          {}
        ]
      ],
      "skills": [
        [
          "string"
        ]
      ],
      "twitterUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countries[]` | array<string> |  |
| `datasetVersion` | string |  |
| `education[]` | array<object> |  |
| `experience[]` | array<object> |  |
| `facebookUrl` | string |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `id` | string |  |
| `industry` | string |  |
| `interests[]` | array<string> |  |
| `jobCompanyId` | string |  |
| `jobCompanyIndustryV2` | string |  |
| `jobCompanyLinkedinId` | string |  |
| `jobCompanyLinkedinUrl` | string |  |
| `jobCompanyName` | string |  |
| `jobCompanySize` | string |  |
| `jobCompanyWebsite` | string |  |
| `jobLastChanged` | date |  |
| `jobLastVerified` | date |  |
| `jobStartDate` | string |  |
| `jobTitle` | string |  |
| `jobTitleClass` | string |  |
| `jobTitleLevels[]` | array<string> |  |
| `jobTitleRole` | string |  |
| `jobTitleSubRole` | string |  |
| `lastName` | string |  |
| `linkedinId` | string |  |
| `linkedinUrl` | string |  |
| `linkedinUsername` | string |  |
| `locationContinent` | string |  |
| `locationCountry` | string |  |
| `profiles[]` | array<object> |  |
| `skills[]` | array<string> |  |
| `twitterUrl` | string |  |

## Native endpoint

Through the native People Data Labs API, this operation is `POST /person/bulk` (base URL `https://api.peopledatalabs.com/v5`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-enrich-people.md) for the provider-specific parameters and requirements.

