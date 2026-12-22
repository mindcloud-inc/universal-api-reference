# RocketReach: Lookup Person

Retrieves a person from RocketReach.

```
POST https://connect.mindcloud.co/v2/universal/apps/rocketReach/actions/lookup-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RocketReach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketReach/actions/lookup-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketReach/actions/lookup-person/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `current_employer` | string | no |  |
| `email` | string | no |  |
| `id` | number | no |  |
| `linkedin_url` | string | no |  |
| `lookup_type` | string | no | Standard, premium, bulk, phone, or enrich lookup mode. |
| `name` | string | no |  |
| `npi_number` | number | no |  |
| `return_cached_emails` | boolean | no | When false, email fields stay null until the lookup completes and verified emails are available from check status or webhooks. |
| `title` | string | no |  |
| `webhook_id` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "birth_year": 1,
      "city": "string",
      "country": "string",
      "country_code": "string",
      "current_employer": "string",
      "current_employer_domain": "string",
      "current_employer_id": 1,
      "current_employer_industry": "string",
      "current_employer_linkedin_url": "https://example.com",
      "current_employer_website": "string",
      "current_personal_email": "ava@example.com",
      "current_title": "string",
      "current_work_email": "ava@example.com",
      "education": [
        {}
      ],
      "emails": [
        {}
      ],
      "id": 1,
      "job_history": [
        {}
      ],
      "linkedin_url": "https://example.com",
      "links": {},
      "location": "string",
      "name": "Ava Chen",
      "phones": [
        {}
      ],
      "profile_list": {},
      "profile_pic": "string",
      "recommended_email": "ava@example.com",
      "recommended_personal_email": "ava@example.com",
      "recommended_professional_email": "ava@example.com",
      "region": "string",
      "return_cached_emails": true,
      "skills": [
        "string"
      ],
      "status": "string",
      "tags": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `birth_year` | number |  |
| `city` | string |  |
| `country` | string |  |
| `country_code` | string |  |
| `current_employer` | string |  |
| `current_employer_domain` | string |  |
| `current_employer_id` | number |  |
| `current_employer_industry` | string |  |
| `current_employer_linkedin_url` | string |  |
| `current_employer_website` | string |  |
| `current_personal_email` | string |  |
| `current_title` | string |  |
| `current_work_email` | string |  |
| `education` | array<object> |  |
| `emails` | array<object> |  |
| `id` | number |  |
| `job_history` | array<object> |  |
| `linkedin_url` | string |  |
| `links` | object |  |
| `location` | string |  |
| `name` | string |  |
| `phones` | array<object> |  |
| `profile_list` | object |  |
| `profile_pic` | string |  |
| `recommended_email` | string |  |
| `recommended_personal_email` | string |  |
| `recommended_professional_email` | string |  |
| `region` | string |  |
| `return_cached_emails` | boolean |  |
| `skills` | array<string> |  |
| `status` | string |  |
| `tags` | array<object> |  |

## Native endpoint

Through the native RocketReach API, this operation is `GET /person/lookup` (base URL `https://api.rocketreach.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-person.md) for the provider-specific parameters and requirements.

