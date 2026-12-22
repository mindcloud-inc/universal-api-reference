# DirectIQ: List Active and Disabled Contacts

Retrieves active and disabled contact counts from DirectIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-active-and-disabled-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DirectIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-active-and-disabled-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-active-and-disabled-contacts/run', {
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

```json
{
  "success": true,
  "data": [
    {
      "active": 1,
      "disabled": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | number |  |
| `disabled` | number |  |

## Native endpoint

Through the native DirectIQ API, this operation is `GET /contacts/contact/getstatuscount` (base URL `https://rest.directiq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-and-disabled-contacts.md) for the provider-specific parameters and requirements.

