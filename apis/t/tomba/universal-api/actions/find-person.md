# Tomba: Find Person

Retrieves person enrichment data from Tomba.

```
POST https://connect.mindcloud.co/v2/universal/apps/tomba/actions/find-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tomba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tomba/actions/find-person/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tomba/actions/find-person/run', {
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
      "email": "ava@example.com",
      "employment": {
        "domain": "string",
        "name": "Ava Chen",
        "title": "string"
      },
      "geo": {
        "countryCode": "string"
      },
      "indexedAt": "2026-05-07T12:00:00.000Z",
      "linkedin": {
        "handle": "https://example.com"
      },
      "location": "string",
      "name": {
        "fullName": "Ava Chen"
      },
      "verification": {
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `employment.domain` | string |  |
| `employment.name` | string |  |
| `employment.title` | string |  |
| `geo.countryCode` | string |  |
| `indexedAt` | date |  |
| `linkedin.handle` | string |  |
| `location` | string |  |
| `name.fullName` | string |  |
| `verification.status` | string |  |

## Native endpoint

Through the native Tomba API, this operation is `GET /people/find` (base URL `https://api.tomba.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-person.md) for the provider-specific parameters and requirements.

