# Random Duck Universal API Examples

These examples use the MindCloud API key and Random Duck connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Duck GIF by Number



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/randomDuck/actions/get-duck-gif-by-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "num": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/randomDuck/actions/get-duck-gif-by-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "num": 1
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
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Duck GIF by Number action reference](actions/get-duck-gif-by-number.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/randomDuck/latest/actions/get-duck-gif-by-number).
