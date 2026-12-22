# AeroLeads: Get LinkedIn Details



```
POST https://connect.mindcloud.co/v2/universal/apps/aeroLeads/actions/get-linked-in-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AeroLeads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aeroLeads/actions/get-linked-in-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkedinUrl": "https://www.linkedin.com/in/example/"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aeroLeads/actions/get-linked-in-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkedinUrl": "https://www.linkedin.com/in/example/"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkedinUrl` | string | yes | LinkedIn profile URL of the prospect. Example: `https://www.linkedin.com/in/example/`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AeroLeads API returns.

## Native endpoint

Through the native AeroLeads API, this operation is `GET /api/get_linkedin_details` (base URL `https://aeroleads.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-linked-in-details.md) for the provider-specific parameters and requirements.

