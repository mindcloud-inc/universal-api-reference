# Smoove: Get Contact

Retrieves a contact from Smoove by identifier.

```
POST https://connect.mindcloud.co/v2/universal/apps/smoove/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smoove `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smoove/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smoove/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `by` | list | no | One of: `CellPhone`, `ContactId`, `Email`, `ExternalId`. Default: `ContactId`. |
| `fields` | string | no |  |
| `includeCustomFields` | boolean | no | Default: `false`. |
| `includeLinkedLists` | boolean | no | Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "c_DaysSinceSignup": 1,
      "campaignSource": "string",
      "canReceiveEmails": true,
      "canReceiveSmsMessages": true,
      "cellPhone": "string",
      "city": "string",
      "company": "string",
      "country": "string",
      "dateOfBirth": "2026-05-07T12:00:00.000Z",
      "deleted": true,
      "email": "ava@example.com",
      "externalId": "string",
      "firstName": "Ava",
      "id": 1,
      "ipSignup": "string",
      "joinSource": "string",
      "lastChanged": "2026-05-07T12:00:00.000Z",
      "lastName": "Chen",
      "listAssociationTime": "2026-05-07T12:00:00.000Z",
      "phone": "string",
      "position": "string",
      "timestampSignup": "2026-05-07T12:00:00.000Z",
      "timestampUnsubscribed": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `c_DaysSinceSignup` | number |  |
| `campaignSource` | string |  |
| `canReceiveEmails` | boolean |  |
| `canReceiveSmsMessages` | boolean |  |
| `cellPhone` | string |  |
| `city` | string |  |
| `company` | string |  |
| `country` | string |  |
| `dateOfBirth` | date |  |
| `deleted` | boolean |  |
| `email` | string |  |
| `externalId` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `ipSignup` | string |  |
| `joinSource` | string |  |
| `lastChanged` | date |  |
| `lastName` | string |  |
| `listAssociationTime` | date |  |
| `phone` | string |  |
| `position` | string |  |
| `timestampSignup` | date |  |
| `timestampUnsubscribed` | date |  |

## Native endpoint

Through the native Smoove API, this operation is `GET /v1/Contacts/:id` (base URL `https://rest.smoove.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

