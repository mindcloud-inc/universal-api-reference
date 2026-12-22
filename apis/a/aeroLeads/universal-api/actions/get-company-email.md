# AeroLeads: Get Company Email



```
POST https://connect.mindcloud.co/v2/universal/apps/aeroLeads/actions/get-company-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AeroLeads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aeroLeads/actions/get-company-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstName": "John",
    "lastName": "Doe",
    "company": "Acme Inc"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aeroLeads/actions/get-company-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstName": "John",
      "lastName": "Doe",
      "company": "Acme Inc"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `firstName` | string | yes | Prospect first name. Example: `John`. |
| `lastName` | string | yes | Prospect last name. Example: `Doe`. |
| `company` | string | yes | Prospect company name. Example: `Acme Inc`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AeroLeads API returns.

## Native endpoint

Through the native AeroLeads API, this operation is `GET /api/get_email_details` (base URL `https://aeroleads.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-email.md) for the provider-specific parameters and requirements.

