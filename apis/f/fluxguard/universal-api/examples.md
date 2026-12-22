# Fluxguard Universal API Examples

These examples use the MindCloud API key and Fluxguard connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Data

Retrieves your Fluxguard account attributes.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/get-account-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/get-account-data/run', {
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
      "created": 1,
      "credits": 1,
      "flags": {},
      "id": "string",
      "lastFreeCredits": 1,
      "lastTouch": 1,
      "notifyGap": 1,
      "plan": 1,
      "siteCount": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Account Data action reference](actions/get-account-data.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fluxguard/latest/actions/get-account-data).

## Add Page

Adds a new page for monitoring in Fluxguard.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/add-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/add-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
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
      "pageId": "string",
      "sessionId": "string",
      "siteId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Page action reference](actions/add-page.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fluxguard/latest/actions/add-page).
