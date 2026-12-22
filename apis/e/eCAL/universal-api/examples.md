# ECAL Universal API Examples

These examples use the MindCloud API key and ECAL connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Calendars

Retrieves calendars from ECAL.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/list-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/list-calendars/run', {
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
      "categoryIds": [
        "string"
      ],
      "feed": "string",
      "genre": "string",
      "id": "string",
      "latestVersion": 1,
      "name": "Ava Chen",
      "note": "string",
      "publisherId": 1,
      "publisherOrgId": 1,
      "reference": "string",
      "subGenre": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Calendars action reference](actions/list-calendars.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eCAL/latest/actions/list-calendars).

## Add Subscriber Subscriptions

Adds calendar subscriptions to an ECAL subscriber.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/add-subscriber-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ecalId": "string",
    "requestBody": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/add-subscriber-subscriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ecalId": "string",
      "requestBody": {}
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
      "calendarIds": [
        "string"
      ],
      "ecalId": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Add Subscriber Subscriptions action reference](actions/add-subscriber-subscriptions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eCAL/latest/actions/add-subscriber-subscriptions).
