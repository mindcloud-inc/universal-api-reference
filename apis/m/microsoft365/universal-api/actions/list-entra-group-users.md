# Microsoft 365: List Entra Group Users

Retrieves Entra group members from Microsoft 365.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/list-entra-group-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/list-entra-group-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365/actions/list-entra-group-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | User OData filters on the dataset |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "classification": {},
      "createdDateTime": "string",
      "deletedDateTime": {},
      "description": "string",
      "displayName": "Ava Chen",
      "expirationDateTime": {},
      "id": "string",
      "isAssignableToRole": {},
      "mail": "string",
      "mailEnabled": true,
      "mailNickname": "Ava Chen",
      "membershipRule": {},
      "membershipRuleProcessingState": {},
      "onPremisesDomainName": {},
      "onPremisesLastSyncDateTime": {},
      "onPremisesNetBiosName": {},
      "onPremisesSamAccountName": {},
      "onPremisesSecurityIdentifier": {},
      "onPremisesSyncEnabled": {},
      "preferredDataLocation": {},
      "preferredLanguage": {},
      "proxyAddresses": [
        "string"
      ],
      "renewedDateTime": "string",
      "securityEnabled": true,
      "securityIdentifier": "string",
      "theme": {},
      "uniqueName": {},
      "visibility": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classification` | object |  |
| `createdDateTime` | string |  |
| `deletedDateTime` | object |  |
| `description` | string |  |
| `displayName` | string |  |
| `expirationDateTime` | object |  |
| `id` | string |  |
| `isAssignableToRole` | object |  |
| `mail` | string |  |
| `mailEnabled` | boolean |  |
| `mailNickname` | string |  |
| `membershipRule` | object |  |
| `membershipRuleProcessingState` | object |  |
| `onPremisesDomainName` | object |  |
| `onPremisesLastSyncDateTime` | object |  |
| `onPremisesNetBiosName` | object |  |
| `onPremisesSamAccountName` | object |  |
| `onPremisesSecurityIdentifier` | object |  |
| `onPremisesSyncEnabled` | object |  |
| `preferredDataLocation` | object |  |
| `preferredLanguage` | object |  |
| `proxyAddresses[]` | string |  |
| `renewedDateTime` | string |  |
| `securityEnabled` | boolean |  |
| `securityIdentifier` | string |  |
| `theme` | object |  |
| `uniqueName` | object |  |
| `visibility` | object |  |

## Native endpoint

Through the native Microsoft 365 API, this operation is `GET /v1.0/groups/:id/members` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-entra-group-users.md) for the provider-specific parameters and requirements.

