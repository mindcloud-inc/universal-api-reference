# SurveyMethods Universal API Examples

These examples use the MindCloud API key and SurveyMethods connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Surveys



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/list-surveys/run', {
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
      "pages": [
        {
          "number": 1,
          "surveys": [
            {
              "closed_date": "2026-05-07T12:00:00.000Z",
              "code": "string",
              "created_date": "2026-05-07T12:00:00.000Z",
              "latest_launch_date": "2026-05-07T12:00:00.000Z",
              "status": "string",
              "title": "string",
              "web_launch_url": "https://example.com"
            }
          ]
        }
      ],
      "rowcount": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Surveys action reference](actions/list-surveys.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/surveyMethods/latest/actions/list-surveys).
