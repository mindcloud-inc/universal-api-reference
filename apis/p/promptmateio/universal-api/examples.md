# Promptmate.io Universal API Examples

These examples use the MindCloud API key and Promptmate.io connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get App Result Rows



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/promptmateio/actions/get-app-result-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/promptmateio/actions/get-app-result-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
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
      "appId": "string",
      "responseFields": [
        {}
      ],
      "resultData": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get App Result Rows action reference](actions/get-app-result-rows.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/promptmateio/latest/actions/get-app-result-rows).

## Create App Job



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/promptmateio/actions/create-app-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "data[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/promptmateio/actions/create-app-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
      "data[]": [{}]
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
      "jobId": "string",
      "jobStatus": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create App Job action reference](actions/create-app-job.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/promptmateio/latest/actions/create-app-job).
