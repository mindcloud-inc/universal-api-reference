# Queue Times Universal API Examples

These examples use the MindCloud API key and Queue Times connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Park Queue Times



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queueTimes/actions/get-park-queue-times/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/queueTimes/actions/get-park-queue-times/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
      "lands": [
        {
          "id": 1,
          "name": "Ava Chen",
          "rides": [
            {
              "id": 1,
              "is_open": true,
              "last_updated": "string",
              "name": "Ava Chen",
              "wait_time": 1
            }
          ]
        }
      ],
      "rides": [
        {
          "id": 1,
          "is_open": true,
          "last_updated": "string",
          "name": "Ava Chen",
          "wait_time": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Park Queue Times action reference](actions/get-park-queue-times.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/queueTimes/latest/actions/get-park-queue-times).
