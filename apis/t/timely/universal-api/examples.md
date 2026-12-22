# Timely Universal API Examples

These examples use the MindCloud API key and Timely connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Token Info

Retrieves details about the current OAuth access token from Timely.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timely/actions/get-current-token-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timely/actions/get-current-token-info/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "application": {
        "name": "Ava Chen",
        "uid": "string"
      },
      "expires_in": 1,
      "resource_owner_id": 1,
      "scope": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Current Token Info action reference](actions/get-current-token-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/timely/latest/actions/get-current-token-info).

## Bulk Import Time Entries

Creates a bulk import job for time entries in Timely.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timely/actions/bulk-import-time-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timely/actions/bulk-import-time-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "created_ids": [
        1
      ],
      "deleted_ids": [
        1
      ],
      "errors": {},
      "job": {},
      "updated_ids": [
        1
      ]
    }
  ],
  "meta": {}
}
```

See the full [Bulk Import Time Entries action reference](actions/bulk-import-time-entries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/timely/latest/actions/bulk-import-time-entries).
