# Ayrshare Universal API Examples

These examples use the MindCloud API key and Ayrshare connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User Profile Details

Retrieves user profile details from Ayrshare.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/get-user-profile-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/get-user-profile-details/run', {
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
      "activeSocialAccounts": [
        "string"
      ],
      "created": {},
      "email": "ava@example.com",
      "lastApiCall": "2026-05-07T12:00:00.000Z",
      "lastUpdated": "2026-05-07T12:00:00.000Z",
      "linkedSocialAccounts": [
        "https://example.com"
      ],
      "monthlyApiCalls": 1,
      "monthlyPostCount": 1,
      "monthlyPostQuota": 1,
      "nextUpdate": "2026-05-07T12:00:00.000Z",
      "refId": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get User Profile Details action reference](actions/get-user-profile-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ayrshare/latest/actions/get-user-profile-details).

## Add RSS Feed

Creates a new RSS feed in Ayrshare.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/add-rss-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "platforms[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/add-rss-feed/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "platforms[]": ["string"]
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
      "code": 1,
      "id": "string",
      "message": "string",
      "status": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Add RSS Feed action reference](actions/add-rss-feed.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ayrshare/latest/actions/add-rss-feed).
