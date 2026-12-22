# Drag'n Survey Universal API Examples

These examples use the MindCloud API key and Drag'n Survey connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Surveys

Retrieves available surveys from Drag'n Survey.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dragnSurvey/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dragnSurvey/actions/list-surveys/run', {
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

See the full [List Surveys action reference](actions/list-surveys.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dragnSurvey/latest/actions/list-surveys).

## Create Collector Custom Links

Creates respondent identification links for a Drag'n Survey collector.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dragnSurvey/actions/create-collector-custom-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dragnSurvey/actions/create-collector-custom-links/run', {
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

See the full [Create Collector Custom Links action reference](actions/create-collector-custom-links.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dragnSurvey/latest/actions/create-collector-custom-links).
