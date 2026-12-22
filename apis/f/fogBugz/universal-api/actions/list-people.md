# FogBugz: List People

Retrieves people from FogBugz.

```
POST https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FogBugz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-people/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fIncludeActive` | boolean | no | Set to true to include active users. |
| `fIncludeNormal` | boolean | no | Set to true to include normal users. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fIncludeDeleted` | boolean | no | Set to true to include deleted users. |
| `fIncludeCommunity` | boolean | no | Set to true to include community users. |
| `fIncludeVirtual` | boolean | no | Set to true to include virtual users. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dtLastActivity": "string",
      "fAdministrator": true,
      "fCommunity": true,
      "fDeleted": true,
      "fNotify": true,
      "fPaletteExpanded": true,
      "fRecurseBugChildren": true,
      "fVirtual": true,
      "ixBugWorkingOn": 1,
      "ixPerson": 1,
      "sEmail": "ava@example.com",
      "sFrom": "string",
      "sFullName": "Ava Chen",
      "sHomepage": "string",
      "sLanguage": "string",
      "sLDAPUid": "string",
      "sLocale": "string",
      "sPhone": "string",
      "sTimeZoneKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dtLastActivity` | string | Last activity timestamp. |
| `fAdministrator` | boolean | Whether the user is an administrator. |
| `fCommunity` | boolean | Whether the user is a community user. |
| `fDeleted` | boolean | Whether the user is deleted. |
| `fNotify` | boolean | Whether notifications are enabled. |
| `fPaletteExpanded` | boolean | Whether the palette is expanded. |
| `fRecurseBugChildren` | boolean | Whether child cases recurse. |
| `fVirtual` | boolean | Whether the user is a virtual user. |
| `ixBugWorkingOn` | number | Current working case ID. |
| `ixPerson` | number | User ID. |
| `sEmail` | string | Email address. |
| `sFrom` | string | From address. |
| `sFullName` | string | Full name. |
| `sHomepage` | string | Homepage URL. |
| `sLanguage` | string | Language key. |
| `sLDAPUid` | string | LDAP UID. |
| `sLocale` | string | Locale key. |
| `sPhone` | string | Phone number. |
| `sTimeZoneKey` | string | Time zone key. |

## Native endpoint

Through the native FogBugz API, this operation is `POST /listPeople` (base URL `{{credentials.siteUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-people.md) for the provider-specific parameters and requirements.

