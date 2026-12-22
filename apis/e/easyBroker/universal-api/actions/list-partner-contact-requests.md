# EasyBroker: List Partner Contact Requests

Retrieves partner contact requests from EasyBroker.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyBroker/actions/list-partner-contact-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyBroker `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyBroker/actions/list-partner-contact-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyBroker/actions/list-partner-contact-requests/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `happenedAfter` | string | no | Contact requests created after the given date. |
| `happenedBefore` | string | no | Contact requests created before the given date. |
| `propertyId` | string | no | Retrieve contact requests for one property. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EasyBroker API returns.

## Native endpoint

Through the native EasyBroker API, this operation is `GET /integration_partners/contact_requests` (base URL `https://api.easybroker.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-partner-contact-requests.md) for the provider-specific parameters and requirements.

