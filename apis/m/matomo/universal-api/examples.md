# Matomo Universal API Examples

These examples use the MindCloud API key and Matomo connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Matomo Version



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/get-matomo-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/get-matomo-version/run', {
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
      "value": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Matomo Version action reference](actions/get-matomo-version.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/matomo/latest/actions/get-matomo-version).

## AbTesting add Experiment



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/ab-testing-add-experiment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idSite": "1",
    "name": "Ava Chen",
    "hypothesis": "string",
    "description": "string",
    "variations": "string",
    "includedTargets": "string",
    "successMetrics": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/ab-testing-add-experiment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idSite": "1",
      "name": "Ava Chen",
      "hypothesis": "string",
      "description": "string",
      "variations": "string",
      "includedTargets": "string",
      "successMetrics": "string"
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
      "label": "string",
      "nb_actions": 1,
      "nb_uniq_visitors": 1,
      "nb_visits": 1,
      "result": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

See the full [AbTesting add Experiment action reference](actions/ab-testing-add-experiment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/matomo/latest/actions/ab-testing-add-experiment).
