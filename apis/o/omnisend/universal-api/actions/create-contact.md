# Omnisend: Create Contact

Creates a contact in Omnisend, or updates an existing one.

```
POST https://connect.mindcloud.co/v2/universal/apps/omnisend/actions/create-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Omnisend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/omnisend/actions/create-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifiers[]": [
      {}
    ],
    "identifiers[].id": "string",
    "identifiers[].type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/omnisend/actions/create-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifiers[]": [{}],
      "identifiers[].id": "string",
      "identifiers[].type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | no |  |
| `birthdate` | date | no |  |
| `city` | string | no |  |
| `country` | string | no |  |
| `countryCode` | string | no |  |
| `firstName` | string | no |  |
| `gender` | string | no |  |
| `identifiers[]` | array<object> | yes |  |
| `identifiers[].channels` | object | no |  |
| `identifiers[].channels.email` | object | no |  |
| `identifiers[].channels.email.status` | string | no |  |
| `identifiers[].channels.email.statusDate` | date | no |  |
| `identifiers[].id` | string | yes |  |
| `identifiers[].sendWelcomeMessage` | boolean | no |  |
| `identifiers[].type` | string | yes |  |
| `lastName` | string | no |  |
| `postalCode` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Omnisend API returns.

## Native endpoint

Through the native Omnisend API, this operation is `POST /v5/contacts` (base URL `https://api.omnisend.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-contact.md) for the provider-specific parameters and requirements.

