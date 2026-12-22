# Jaicob: List Vacancies



```
POST https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/list-vacancies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jaicob `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/list-vacancies/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/list-vacancies/run', {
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
| `clientId` | string | no |  |
| `locationId` | string | no |  |
| `query` | string | no |  |
| `city` | string | no |  |
| `onlyRemote` | boolean | no |  |
| `jobCategoryIds[]` | array<number> | no |  |
| `industryIds[]` | array<number> | no |  |
| `seniorityIds[]` | array<number> | no |  |
| `educationLevelIds[]` | array<number> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicationSettings": {},
      "bannerImage": "string",
      "client": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "educationLevel": {},
      "employmentType": "string",
      "id": "string",
      "industry": {},
      "jobCategory": {},
      "languages": [
        {}
      ],
      "location": {},
      "locations": [
        {}
      ],
      "salary": {},
      "seniority": {},
      "skills": [
        {}
      ],
      "startDate": "2026-05-07T12:00:00.000Z",
      "tags": [
        "string"
      ],
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workingHours": {},
      "yearsOfExperience": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicationSettings` | object |  |
| `bannerImage` | string |  |
| `client` | object |  |
| `createdAt` | date |  |
| `description` | string |  |
| `educationLevel` | object |  |
| `employmentType` | string |  |
| `id` | string |  |
| `industry` | object |  |
| `jobCategory` | object |  |
| `languages` | array<object> |  |
| `location` | object |  |
| `locations` | array<object> |  |
| `salary` | object |  |
| `seniority` | object |  |
| `skills` | array<object> |  |
| `startDate` | date |  |
| `tags` | array<string> |  |
| `title` | string |  |
| `updatedAt` | date |  |
| `workingHours` | object |  |
| `yearsOfExperience` | number |  |

## Native endpoint

Through the native Jaicob API, this operation is `GET /vacancies/public` (base URL `https://api.jaicob.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-vacancies.md) for the provider-specific parameters and requirements.

