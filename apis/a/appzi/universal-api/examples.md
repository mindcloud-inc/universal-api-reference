# Appzi Universal API Examples

These examples use the MindCloud API key and Appzi connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Portal Survey Configurations

Retrieves portal survey configurations from Appzi.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appzi/actions/list-portal-survey-configurations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalToken": "fYbQ6"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appzi/actions/list-portal-survey-configurations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalToken": "fYbQ6"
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

See the full [List Portal Survey Configurations action reference](actions/list-portal-survey-configurations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/appzi/latest/actions/list-portal-survey-configurations).

## Add Custom Feedback Data

Generates Appzi custom feedback data settings.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appzi/actions/add-custom-feedback-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appzi/actions/add-custom-feedback-data/run', {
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

See the full [Add Custom Feedback Data action reference](actions/add-custom-feedback-data.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/appzi/latest/actions/add-custom-feedback-data).
