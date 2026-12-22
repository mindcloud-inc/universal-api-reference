# People Data Labs: Search People



```
POST https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/search-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a People Data Labs `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/search-people/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peopleDataLabs/actions/search-people/run', {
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
| `sql` | string | yes | SQL query used to search People Data Labs person records. Must be of the form SELECT * FROM person WHERE ... |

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
      "githubUrl": "https://example.com",
      "id": "string",
      "industry": "string",
      "interests": [
        [
          "string"
        ]
      ],
      "jobCompanyId": "string",
      "jobCompanyIndustry": "string",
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
| `githubUrl` | string |  |
| `id` | string |  |
| `industry` | string |  |
| `interests[]` | array<string> |  |
| `jobCompanyId` | string |  |
| `jobCompanyIndustry` | string |  |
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

Through the native People Data Labs API, this operation is `GET /person/search` (base URL `https://api.peopledatalabs.com/v5`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-people.md) for the provider-specific parameters and requirements.

