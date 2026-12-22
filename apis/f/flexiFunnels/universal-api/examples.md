# FlexiFunnels Universal API Examples

These examples use the MindCloud API key and FlexiFunnels connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Profile

Retrieves the authenticated member profile from FlexiFunnels.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexiFunnels/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexiFunnels/actions/get-profile/run', {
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

See the full [Get Profile action reference](actions/get-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flexiFunnels/latest/actions/get-profile).

## Mark Complete

Marks a lesson complete in FlexiFunnels.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexiFunnels/actions/mark-complete/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "funnelPageId": "1027516",
    "courseId": "91090",
    "lessonId": "545366"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexiFunnels/actions/mark-complete/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "funnelPageId": "1027516",
      "courseId": "91090",
      "lessonId": "545366"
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

See the full [Mark Complete action reference](actions/mark-complete.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flexiFunnels/latest/actions/mark-complete).
