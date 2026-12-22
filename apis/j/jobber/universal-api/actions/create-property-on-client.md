# Jobber: Create Property on Client



```
POST https://connect.mindcloud.co/v2/universal/apps/jobber/actions/create-property-on-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jobber `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jobber/actions/create-property-on-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jobber/actions/create-property-on-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | string | yes | Jobber client ID that will own the property. |
| `street1` | string | no | First street line. |
| `street2` | string | no | Second street line. |
| `city` | string | no | Property city. |
| `province` | string | no | Property province or state. |
| `postalCode` | string | no | Property postal code. |
| `country` | string | no | Property country. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Jobber API returns.

## Native endpoint

Through the native Jobber API, this operation is `POST graphql` (base URL `https://api.getjobber.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-property-on-client.md) for the provider-specific parameters and requirements.

