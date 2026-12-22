# Intervals.icu Universal API Examples

These examples use the MindCloud API key and Intervals.icu connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Athlete

Retrieves an athlete from Intervals.icu.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intervalsicu/actions/get-athlete/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intervalsicu/actions/get-athlete/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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

See the full [Get Athlete action reference](actions/get-athlete.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/intervalsicu/latest/actions/get-athlete).

## Add Activity Message

Adds an activity message in Intervals.icu.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intervalsicu/actions/add-activity-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intervalsicu/actions/add-activity-message/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Add Activity Message action reference](actions/add-activity-message.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/intervalsicu/latest/actions/add-activity-message).
