# Wufoo: List Users

Retrieves users from Wufoo.

```
POST https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wufoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "adminAccess": "string",
      "company": "string",
      "createForms": "string",
      "createReports": "string",
      "createThemes": "string",
      "email": "ava@example.com",
      "hash": "string",
      "httpsEnabled": "string",
      "image": "string",
      "imageUrlBig": "https://example.com",
      "imageUrlSmall": "https://example.com",
      "isAccountOwner": "string",
      "linkForms": "https://example.com",
      "linkReports": "https://example.com",
      "timeZone": "string",
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adminAccess` | string | Whether the user has admin access. |
| `company` | string | Company name on the Wufoo account. |
| `createForms` | string | Whether the user can create forms. |
| `createReports` | string | Whether the user can create reports. |
| `createThemes` | string | Whether the user can create themes. |
| `email` | string | User email address. |
| `hash` | string | Wufoo user hash identifier. |
| `httpsEnabled` | string | Whether HTTPS is enabled for the account. |
| `image` | string | Wufoo avatar image name. |
| `imageUrlBig` | string | Large avatar image URL. |
| `imageUrlSmall` | string | Small avatar image URL. |
| `isAccountOwner` | string | Whether the user owns the account. |
| `linkForms` | string | API URL for the user's forms. |
| `linkReports` | string | API URL for the user's reports. |
| `timeZone` | string | User time zone offset. |
| `user` | string | Wufoo username. |

## Native endpoint

Through the native Wufoo API, this operation is `GET /users.json` (base URL `https://{{credentials.subdomain}}.wufoo.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

