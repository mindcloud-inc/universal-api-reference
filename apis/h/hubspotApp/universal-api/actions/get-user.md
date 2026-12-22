# HubSpot: Get User

Retrieves a user from HubSpot by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | The ID of the user to retrieve. Example: `12345`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idProperty` | list | no | Which unique user identifier the `userId` value represents. One of: `hs_email`, `hs_internal_user_id`. |
| `properties` | string | no | Comma-separated list of properties to return. Accepts multiple values in one string, delimited by `,`. Example: `firstname,lastname`. |
| `propertiesWithHistory` | string | no | Comma-separated list of properties to return with value history. Accepts multiple values in one string, delimited by `,`. Example: `firstname`. |
| `associations` | string | no | Comma-separated list of object associations to retrieve with the user. Accepts multiple values in one string, delimited by `,`. Example: `companies,deals`. |
| `archived` | boolean | no | Whether to return archived records. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "properties": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the user record is archived. |
| `createdAt` | date | When the user record was created. |
| `id` | string | The CRM user record ID. |
| `properties` | object | The returned user properties. |
| `updatedAt` | date | When the user record was last updated. |
| `url` | string | The HubSpot settings URL for the user. |

## Native endpoint

Through the native HubSpot API, this operation is `GET crm/v3/objects/users/:userId` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

