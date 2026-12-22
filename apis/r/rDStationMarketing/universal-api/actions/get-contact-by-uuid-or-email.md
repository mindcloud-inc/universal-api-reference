# RD Station Marketing: Get Contact by UUID or Email



```
POST https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/get-contact-by-uuid-or-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RD Station Marketing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/get-contact-by-uuid-or-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "email",
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/get-contact-by-uuid-or-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "email",
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | list<string> | yes | Identifier type in path (uuid or email). One of: `email`, `uuid`. |
| `value` | string | yes | Identifier value in path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "birthdate": "2026-05-07T12:00:00.000Z",
      "city": "string",
      "country": "string",
      "email": "ava@example.com",
      "extraEmails": [
        [
          "ava@example.com"
        ]
      ],
      "jobTitle": "string",
      "legalBases": [
        {
          "category": "string",
          "status": "string",
          "type": "string"
        }
      ],
      "links": [
        {
          "href": "https://example.com"
        }
      ],
      "mobilePhone": "string",
      "name": "Ava Chen",
      "personalPhone": "string",
      "state": "string",
      "tags": [
        [
          "string"
        ]
      ],
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `birthdate` | date |  |
| `city` | string |  |
| `country` | string |  |
| `email` | string |  |
| `extraEmails[]` | array<string> |  |
| `jobTitle` | string |  |
| `legalBases[].category` | string |  |
| `legalBases[].status` | string |  |
| `legalBases[].type` | string |  |
| `links[].href` | string |  |
| `mobilePhone` | string |  |
| `name` | string |  |
| `personalPhone` | string |  |
| `state` | string |  |
| `tags[]` | array<string> |  |
| `uuid` | string |  |

## Native endpoint

Through the native RD Station Marketing API, this operation is `GET /platform/contacts/:identifier::value` (base URL `https://api.rd.services`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-by-uuid-or-email.md) for the provider-specific parameters and requirements.

