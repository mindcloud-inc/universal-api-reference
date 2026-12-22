# SurveySparrow Universal API Examples

These examples use the MindCloud API key and SurveySparrow connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Export Translation

Retrieves a translation Excel file from SurveySparrow.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/export-translation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": 1,
    "languageCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/export-translation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": 1,
      "languageCode": "string"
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
      "translation_file": "string"
    }
  ],
  "meta": {}
}
```

See the full [Export Translation action reference](actions/export-translation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/surveySparrow/latest/actions/export-translation).

## Create Audit Log Event

Creates a subscribed audit log event in SurveySparrow.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/create-audit-log-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "events[]": [
      {}
    ],
    "httpMethod": "string",
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/create-audit-log-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "events[]": [{}],
      "httpMethod": "string",
      "url": "https://example.com"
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
      "events": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Create Audit Log Event action reference](actions/create-audit-log-event.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/surveySparrow/latest/actions/create-audit-log-event).
