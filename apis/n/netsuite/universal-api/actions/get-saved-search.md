# NetSuite - Advanced: Search using Saved Search

Search using a previously saved search using NetSuite's Query Language

```
POST https://connect.mindcloud.co/v2/universal/apps/netsuite/actions/get-saved-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetSuite - Advanced `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netsuite/actions/get-saved-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netsuite/actions/get-saved-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `savedSearchId` | list | no |  |
| `savedSearchLink` | object | no | This is a display only component. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `savedSearchType` | string | no | Some saved searches (like Inventory Balance or System Notes) aren’t tied to a record type, so NetSuite can’t determine their type automatically. Providing the saved search type ensures the search can be loaded and executed correctly. |
| `includeIds` | boolean | no | Return the ID value of lookups in addition to their text labels. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native NetSuite - Advanced API returns.

## Native endpoint

Through the native NetSuite - Advanced API, this operation is `POST https://{{credentials.accountId}}.restlets.api.netsuite.com/app/site/hosting/restlet.nl` (base URL `https://{{credentials.accountId}}.suitetalk.api.netsuite.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-saved-search.md) for the provider-specific parameters and requirements.

