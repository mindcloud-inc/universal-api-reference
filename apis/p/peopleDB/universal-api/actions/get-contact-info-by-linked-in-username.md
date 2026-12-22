# PeopleDB: Get Contact Info by LinkedIn Username

Retrieves contact info from PeopleDB by LinkedIn username.

```
POST https://connect.mindcloud.co/v2/universal/apps/peopleDB/actions/get-contact-info-by-linked-in-username/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PeopleDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peopleDB/actions/get-contact-info-by-linked-in-username/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkedinPublicIdentifier": "e.g. dhh"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peopleDB/actions/get-contact-info-by-linked-in-username/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkedinPublicIdentifier": "e.g. dhh"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkedinPublicIdentifier` | string | yes | LinkedIn public identifier (username) to search by. Example: `e.g. dhh`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emailAddresses": [
        "ava@example.com"
      ],
      "facebookUsername": "Ava Chen",
      "githubId": 1,
      "githubLogin": "string",
      "githubUsername": "Ava Chen",
      "linkedinId": 1,
      "linkedinPublicIdentifier": "https://example.com",
      "personalEmailAddresses": [
        "ava@example.com"
      ],
      "phoneNumbers": [
        "string"
      ],
      "twitterUsername": "Ava Chen",
      "workEmailAddresses": [
        "ava@example.com"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emailAddresses` | array<string> |  |
| `facebookUsername` | string |  |
| `githubId` | number |  |
| `githubLogin` | string |  |
| `githubUsername` | string |  |
| `linkedinId` | number |  |
| `linkedinPublicIdentifier` | string |  |
| `personalEmailAddresses` | array<string> |  |
| `phoneNumbers` | array<string> |  |
| `twitterUsername` | string |  |
| `workEmailAddresses` | array<string> |  |

## Native endpoint

Through the native PeopleDB API, this operation is `GET /people` (base URL `https://peopledb.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-info-by-linked-in-username.md) for the provider-specific parameters and requirements.

