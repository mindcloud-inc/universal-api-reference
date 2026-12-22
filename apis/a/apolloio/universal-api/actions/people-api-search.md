# Apollo: People API Search



```
POST https://connect.mindcloud.co/v2/universal/apps/apolloio/actions/people-api-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apollo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apolloio/actions/people-api-search/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apolloio/actions/people-api-search/run', {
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
| `personTitles[]` | array<string> | no |  |
| `includeSimilarTitles` | boolean | no |  |
| `organizationIds[]` | array<string> | no |  |
| `qOrganizationDomainsList[]` | array<string> | no |  |
| `personSeniorities` | list<string> | no | One of: `c_suite`, `director`, `entry`, `founder`, `head`, `intern`, `manager`, `owner`, `partner`, `senior`, `vp`. Accepts multiple values as an array. |
| `personLocations[]` | array<string> | no |  |
| `organizationLocations[]` | array<string> | no |  |
| `organizationNumEmployeesRanges[]` | array<string> | no |  |
| `contactEmailStatus` | list<string> | no | One of: `likely to engage`, `unavailable`, `unverified`, `verified`. Accepts multiple values as an array. |
| `qPersonName` | string | no |  |
| `currentlyUsingAnyOfTechnologyUids[]` | array<string> | no |  |
| `notOrganizationWebsitesList[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "firstName": "Ava",
      "hasCity": true,
      "hasCountry": true,
      "hasDirectPhone": "string",
      "hasEmail": true,
      "hasState": true,
      "id": "string",
      "lastNameObfuscated": "Chen",
      "lastRefreshedAt": "string",
      "organization": {
        "hasCity": true,
        "hasCountry": true,
        "hasEmployeeCount": true,
        "hasIndustry": true,
        "hasPhone": true,
        "hasRevenue": true,
        "hasState": true,
        "hasZipCode": true,
        "name": "Ava Chen"
      },
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `firstName` | string |  |
| `hasCity` | boolean |  |
| `hasCountry` | boolean |  |
| `hasDirectPhone` | string |  |
| `hasEmail` | boolean |  |
| `hasState` | boolean |  |
| `id` | string |  |
| `lastNameObfuscated` | string |  |
| `lastRefreshedAt` | string |  |
| `organization` | object |  |
| `organization.hasCity` | boolean |  |
| `organization.hasCountry` | boolean |  |
| `organization.hasEmployeeCount` | boolean |  |
| `organization.hasIndustry` | boolean |  |
| `organization.hasPhone` | boolean |  |
| `organization.hasRevenue` | boolean |  |
| `organization.hasState` | boolean |  |
| `organization.hasZipCode` | boolean |  |
| `organization.name` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Apollo API, this operation is `POST v1/mixed_people/api_search` (base URL `https://app.apollo.io/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/people-api-search.md) for the provider-specific parameters and requirements.

