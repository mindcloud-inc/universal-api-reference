# DirectIQ: Delete contacts from suppression list

Deletes contacts from a suppression list in DirectIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/directiq/actions/delete-contacts-from-suppression-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DirectIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/delete-contacts-from-suppression-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directiq/actions/delete-contacts-from-suppression-list/run', {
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



## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native DirectIQ API returns.

## Native endpoint

Through the native DirectIQ API, this operation is `POST /contacts/suppressionlist/deletecontacts` (base URL `https://rest.directiq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-contacts-from-suppression-list.md) for the provider-specific parameters and requirements.

