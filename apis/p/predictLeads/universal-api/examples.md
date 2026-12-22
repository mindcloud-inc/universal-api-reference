# PredictLeads Universal API Examples

These examples use the MindCloud API key and PredictLeads connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve API Subscription Information

Retrieves API subscription details from the PredictLeads API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/retrieve-api-subscription-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/retrieve-api-subscription-information/run', {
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

See the full [Retrieve API Subscription Information action reference](actions/retrieve-api-subscription-information.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/predictLeads/latest/actions/retrieve-api-subscription-information).

## Follow Company

Follows a company in the PredictLeads API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/follow-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyIdOrDomain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/follow-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyIdOrDomain": "string"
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
      "success": {
        "message": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Follow Company action reference](actions/follow-company.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/predictLeads/latest/actions/follow-company).
