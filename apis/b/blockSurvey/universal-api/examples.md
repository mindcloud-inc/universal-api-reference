# BlockSurvey Universal API Examples

These examples use the MindCloud API key and BlockSurvey connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Survey Cut Off Date

Retrieves a survey cut off date from BlockSurvey.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/get-survey-cut-off-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/get-survey-cut-off-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "string"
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
      "scheduledStartDate": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Survey Cut Off Date action reference](actions/get-survey-cut-off-date.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/blockSurvey/latest/actions/get-survey-cut-off-date).

## Create Contact

Creates a new contact in BlockSurvey.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/create-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string",
    "listId": "string",
    "listPublicKey": "string",
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blockSurvey/actions/create-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string",
      "listId": "string",
      "listPublicKey": "string",
      "email": "ava@example.com"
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
      "recordId": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Create Contact action reference](actions/create-contact.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/blockSurvey/latest/actions/create-contact).
