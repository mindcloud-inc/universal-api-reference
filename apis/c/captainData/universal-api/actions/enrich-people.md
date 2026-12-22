# Captain Data: Enrich People

Retrieves detailed person data from Captain Data by LinkedIn URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/captainData/actions/enrich-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Captain Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/captainData/actions/enrich-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkedinProfileUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/captainData/actions/enrich-people/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkedinProfileUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkedinProfileUrl` | string | yes | LinkedIn profile URL to enrich. |
| `fullEnrich` | boolean | no | Include additional experiences, skills, and education details. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "birth_date": "string",
      "company_name": "Ava Chen",
      "company_uid": "string",
      "education": [
        {}
      ],
      "experiences": [
        {}
      ],
      "first_name": "Ava",
      "full_name": "Ava Chen",
      "headline": "string",
      "job_title": "string",
      "languages": [
        "string"
      ],
      "last_name": "Chen",
      "li_company_id": "string",
      "li_company_url": "https://example.com",
      "li_number_connections": 1,
      "li_number_followers": 1,
      "li_people_post_search_url": "https://example.com",
      "li_profile_country": "string",
      "li_profile_handle": "string",
      "li_profile_id": 1,
      "li_profile_image_url": "https://example.com",
      "li_profile_language": "string",
      "li_profile_url": "https://example.com",
      "li_school_url": "https://example.com",
      "location": "string",
      "open_to_work": true,
      "past_company_name": "Ava Chen",
      "past_company_uid": "string",
      "past_job_title": "string",
      "past_li_company_id": "string",
      "past_li_company_url": "https://example.com",
      "school_name": "Ava Chen",
      "skills": [
        {}
      ],
      "summary": "string",
      "uid": "string",
      "volunteer_experiences": [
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
| `birth_date` | string |  |
| `company_name` | string |  |
| `company_uid` | string |  |
| `education` | array<object> |  |
| `experiences` | array<object> |  |
| `first_name` | string |  |
| `full_name` | string |  |
| `headline` | string |  |
| `job_title` | string |  |
| `languages` | array<string> |  |
| `last_name` | string |  |
| `li_company_id` | string |  |
| `li_company_url` | string |  |
| `li_number_connections` | number |  |
| `li_number_followers` | number |  |
| `li_people_post_search_url` | string |  |
| `li_profile_country` | string |  |
| `li_profile_handle` | string |  |
| `li_profile_id` | number |  |
| `li_profile_image_url` | string |  |
| `li_profile_language` | string |  |
| `li_profile_url` | string |  |
| `li_school_url` | string |  |
| `location` | string |  |
| `open_to_work` | boolean |  |
| `past_company_name` | string |  |
| `past_company_uid` | string |  |
| `past_job_title` | string |  |
| `past_li_company_id` | string |  |
| `past_li_company_url` | string |  |
| `school_name` | string |  |
| `skills` | array<object> |  |
| `summary` | string |  |
| `uid` | string |  |
| `volunteer_experiences` | array<object> |  |

## Native endpoint

Through the native Captain Data API, this operation is `GET /people/enrich` (base URL `https://api.captaindata.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-people.md) for the provider-specific parameters and requirements.

