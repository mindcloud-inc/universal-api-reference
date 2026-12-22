# Beehiiv Universal API Examples

These examples use the MindCloud API key and Beehiiv connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Publications

Retrieves publications from Beehiiv.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beehiiv/actions/list-publications/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beehiiv/actions/list-publications/run', {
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

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [List Publications action reference](actions/list-publications.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/beehiiv/latest/actions/list-publications).

## Add Subscription Tag

Adds tags to a subscription in Beehiiv.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beehiiv/actions/add-subscription-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicationId": "string",
    "subscriptionId": "string",
    "tags[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beehiiv/actions/add-subscription-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publicationId": "string",
      "subscriptionId": "string",
      "tags[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add Subscription Tag action reference](actions/add-subscription-tag.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/beehiiv/latest/actions/add-subscription-tag).
