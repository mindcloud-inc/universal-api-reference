# Reamaze: List Conversations



```
POST https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-conversations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reamaze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/list-conversations/run', {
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
| `filter` | string | no | Conversation scope filter. Supported values include archived, open, unassigned, or all. |
| `archived` | string | no | `filter` with `archived`, `open`, `unassigned`, or `all` will show only Archived, Open, Unassigned or All conversations, respectively. |
| `open` | string | no | `filter` with `archived`, `open`, `unassigned`, or `all` will show only Archived, Open, Unassigned or All conversations, respectively. |
| `unassigned` | string | no | `filter` with `archived`, `open`, `unassigned`, or `all` will show only Archived, Open, Unassigned or All conversations, respectively. |
| `all` | string | no | `filter` with `archived`, `open`, `unassigned`, or `all` will show only Archived, Open, Unassigned or All conversations, respectively. |
| `forEmail` | string | no | Return only conversations relevant to the given user email. |
| `email` | string | no | `for` with a value matching a known user `email` will return only conversations relevant to that user. For example, for a customer user, this would be conversations visible to that customer. |
| `forId` | string | no | Return only conversations relevant to the given customer SSO ID. |
| `id` | string | no | `for_id` with a value matching a known user `id` (from SSO) will return only conversations relevant to that customer user. |
| `sort` | string | no | Supported values include updated or changed. |
| `updated` | date | no | `sort` with a value of `updated` will return conversations in descending order of last customer update. A value of `changed` will return conversations in descending order of any update or status change. The default sort order is by conversation `create_at`. |
| `tag` | string | no | Comma-separated conversation tags to match. |
| `category` | string | no | Return only conversations from the given channel slug. |
| `dataKeyValue` | string | no | `data` with a hash of key/value pairs (e.g. `data[key]=value`) will return conversations with `data` matching those key/value pairs. |
| `startDate` | date | no | Filter by latest customer message on or after this ISO 8601 date-time. |
| `endDate` | date | no | Filter by latest customer message on or before this ISO 8601 date-time. |
| `origin` | string | no | Filter by conversation origin, for example email, chat, api, instagram, sms, voice, custom, staff, or form. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversations": [
        {}
      ],
      "pageCount": 1,
      "pageSize": 1,
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversations` | array<object> |  |
| `pageCount` | number |  |
| `pageSize` | number |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Reamaze API, this operation is `GET /conversations` (base URL `https://{{credentials.brand}}.reamaze.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversations.md) for the provider-specific parameters and requirements.

