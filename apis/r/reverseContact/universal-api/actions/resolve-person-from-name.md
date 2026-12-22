# Reverse Contact: Resolve Person From Name



```
POST https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/resolve-person-from-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reverse Contact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/resolve-person-from-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstName": "Ava",
    "lastName": "Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/resolve-person-from-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstName": "Ava",
      "lastName": "Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `firstName` | string | yes | Person first name. |
| `lastName` | string | yes | Person last name. |
| `companyDomain` | string | no | Company domain. Provide this or company name. |
| `companyName` | string | no | Company name. Provide this or company domain. |
| `webhookUrl` | string | no | HTTPS callback URL for async results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentCompanyLinkedinId": "https://example.com",
      "currentCompanyName": "Ava Chen",
      "currentPositionTitle": "string",
      "firstName": "Ava",
      "headline": "string",
      "lastName": "Chen",
      "linkedinUrl": "https://example.com",
      "location": {
        "city": "string",
        "country": "string",
        "countryCode": "string",
        "state": "string"
      },
      "publicId": "string",
      "updateDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentCompanyLinkedinId` | string |  |
| `currentCompanyName` | string |  |
| `currentPositionTitle` | string |  |
| `firstName` | string |  |
| `headline` | string |  |
| `lastName` | string |  |
| `linkedinUrl` | string |  |
| `location.city` | string |  |
| `location.country` | string |  |
| `location.countryCode` | string |  |
| `location.state` | string |  |
| `publicId` | string |  |
| `updateDate` | date |  |

## Native endpoint

Through the native Reverse Contact API, this operation is `POST /v2/resolve/persons/name` (base URL `https://api.reversecontact.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/resolve-person-from-name.md) for the provider-specific parameters and requirements.

