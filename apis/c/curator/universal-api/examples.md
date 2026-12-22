# Curator Universal API Examples

These examples use the MindCloud API key and Curator connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Feeds

Retrieves feeds from Curator.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/curator/actions/list-feeds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/curator/actions/list-feeds/run', {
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
      "apiId": "string",
      "cacheTime": 1,
      "id": "string",
      "isLatestVersion": true,
      "moderation": "string",
      "name": "Ava Chen",
      "postCount": 1,
      "postStatus": 1,
      "publicKey": "string",
      "slug": "string",
      "type": "string",
      "widgetTheme": "string",
      "widgetType": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Feeds action reference](actions/list-feeds.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/curator/latest/actions/list-feeds).

## Create Ad

Creates an ad or custom post in Curator.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/curator/actions/create-ad/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "feedId": "string",
    "networkId": 1,
    "name": "Ava Chen",
    "positionStart": 1,
    "positionRepeats": true,
    "text": "string",
    "status": "string",
    "clickAction": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/curator/actions/create-ad/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "feedId": "string",
      "networkId": 1,
      "name": "Ava Chen",
      "positionStart": 1,
      "positionRepeats": true,
      "text": "string",
      "status": "string",
      "clickAction": "string"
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
      "clickAction": "string",
      "feedId": "string",
      "id": "string",
      "name": "Ava Chen",
      "networkId": 1,
      "networkName": "Ava Chen",
      "positionRepeatInterval": 1,
      "positionRepeats": true,
      "positionStart": 1,
      "slug": "string",
      "status": "string",
      "text": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Ad action reference](actions/create-ad.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/curator/latest/actions/create-ad).
