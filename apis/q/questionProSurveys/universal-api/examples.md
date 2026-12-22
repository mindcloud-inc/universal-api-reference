# QuestionPro Surveys Universal API Examples

These examples use the MindCloud API key and QuestionPro Surveys connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Organization



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "1234567"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "1234567"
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
      "accountRepEmail": "ava@example.com",
      "dashboardUserCount": 1,
      "license": "string",
      "name": "Ava Chen",
      "organizationID": 1,
      "primaryAccountID": 1,
      "primaryAccountUsername": "Ava Chen",
      "shortUrl": "https://example.com",
      "smtpRelay": "string",
      "styleSheet": "string",
      "usage": {},
      "userCount": 1,
      "welcomeHTML": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Organization action reference](actions/get-organization.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/questionProSurveys/latest/actions/get-organization).
