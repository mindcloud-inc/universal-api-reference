# Karma CRM Universal API Examples

These examples use the MindCloud API key and Karma CRM connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Social Account Types

Retrieves social account types from Karma CRM.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/karmaCRM/actions/list-social-account-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/karmaCRM/actions/list-social-account-types/run', {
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
      "id": 1,
      "index": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Social Account Types action reference](actions/list-social-account-types.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/karmaCRM/latest/actions/list-social-account-types).

## Apply Campaign

Applies a campaign to a record in Karma CRM.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/karmaCRM/actions/apply-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignEntry": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/karmaCRM/actions/apply-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignEntry": {}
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

See the full [Apply Campaign action reference](actions/apply-campaign.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/karmaCRM/latest/actions/apply-campaign).
