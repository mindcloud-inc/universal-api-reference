# MerrenIO Universal API Examples

These examples use the MindCloud API key and MerrenIO connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Filter Compare And Export Responses



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/filter-compare-and-export-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "question",
    "surveyId": "680000000000000000000000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/filter-compare-and-export-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "question",
      "surveyId": "680000000000000000000000"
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

See the full [Filter Compare And Export Responses action reference](actions/filter-compare-and-export-responses.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/merrenIO/latest/actions/filter-compare-and-export-responses).

## Add Section



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/add-section/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input.title": "string",
    "input.surveyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/add-section/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input.title": "string",
      "input.surveyId": "string"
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

See the full [Add Section action reference](actions/add-section.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/merrenIO/latest/actions/add-section).
