# Wiza: Prospect Search

Finds the number of matching prospects in Wiza.

```
POST https://connect.mindcloud.co/v2/universal/apps/wiza/actions/prospect-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wiza `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiza/actions/prospect-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filters": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wiza/actions/prospect-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filters": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | object | yes | Prospect search filters object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "profiles": [
          {
            "full_name": "Ava Chen",
            "job_company_name": "Ava Chen",
            "job_title": "string",
            "linkedin_url": "https://example.com",
            "location_name": "Ava Chen"
          }
        ],
        "total": 1
      },
      "status": {
        "code": 1,
        "message": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.profiles` | array<object> | Matching profiles returned by the search. |
| `data.profiles[].full_name` | string | Prospect full name. |
| `data.profiles[].job_company_name` | string | Current company name. |
| `data.profiles[].job_title` | string | Current job title. |
| `data.profiles[].linkedin_url` | string | Prospect LinkedIn URL. |
| `data.profiles[].location_name` | string | Prospect location. |
| `data.total` | number | Total number of matching profiles. |
| `status.code` | number | HTTP-style status code returned by Wiza. |
| `status.message` | string | Status message from Wiza. |

## Native endpoint

Through the native Wiza API, this operation is `POST /prospects/search` (base URL `https://wiza.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/prospect-search.md) for the provider-specific parameters and requirements.

