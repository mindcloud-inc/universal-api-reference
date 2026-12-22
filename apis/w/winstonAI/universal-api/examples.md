# Winston AI Universal API Examples

These examples use the MindCloud API key and Winston AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Compare Text



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/compare-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstText": "Text to compare against the second input",
    "secondText": "Second text to compare"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/compare-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstText": "Text to compare against the second input",
      "secondText": "Second text to compare"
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
      "credits_remaining": 1,
      "credits_used": 1,
      "first_text": {},
      "second_text": {},
      "similarity_score": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Compare Text action reference](actions/compare-text.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/winstonAI/latest/actions/compare-text).
