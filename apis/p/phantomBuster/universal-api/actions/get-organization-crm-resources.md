# PhantomBuster: Get Organization CRM Resources

Retrieves organization CRM resources from PhantomBuster.

```
POST https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-organization-crm-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhantomBuster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-organization-crm-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceType": "account_info"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-organization-crm-resources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceType": "account_info"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resourceType` | list | yes | Type of CRM resource to fetch. Allowed values: account_info, contact_lists, contact_properties. One of: `account_info`, `contact_lists`, `contact_properties`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PhantomBuster API returns.

## Native endpoint

Through the native PhantomBuster API, this operation is `GET /orgs/fetch-crm-resources` (base URL `https://api.phantombuster.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-crm-resources.md) for the provider-specific parameters and requirements.

