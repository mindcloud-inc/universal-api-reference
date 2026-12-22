# Tomba: Combined Enrichment

Retrieves combined enrichment data from Tomba.

```
POST https://connect.mindcloud.co/v2/universal/apps/tomba/actions/combined-enrichment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tomba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tomba/actions/combined-enrichment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tomba/actions/combined-enrichment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {
        "description": "string",
        "domain": "string",
        "linkedin": {
          "handle": "https://example.com"
        },
        "metrics": {
          "employees": "string"
        },
        "name": "Ava Chen"
      },
      "person": {
        "email": "ava@example.com",
        "employment": {
          "name": "Ava Chen",
          "title": "string"
        },
        "linkedin": {
          "handle": "https://example.com"
        },
        "name": {
          "fullName": "Ava Chen"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company.description` | string |  |
| `company.domain` | string |  |
| `company.linkedin.handle` | string |  |
| `company.metrics.employees` | string |  |
| `company.name` | string |  |
| `person.email` | string |  |
| `person.employment.name` | string |  |
| `person.employment.title` | string |  |
| `person.linkedin.handle` | string |  |
| `person.name.fullName` | string |  |

## Native endpoint

Through the native Tomba API, this operation is `GET /combined/find` (base URL `https://api.tomba.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/combined-enrichment.md) for the provider-specific parameters and requirements.

