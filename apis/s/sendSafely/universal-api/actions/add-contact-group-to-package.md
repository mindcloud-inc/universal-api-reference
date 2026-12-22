# SendSafely: Add Contact Group to Package



```
POST https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/add-contact-group-to-package/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendSafely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/add-contact-group-to-package/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/add-contact-group-to-package/run', {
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
      "contactGroupId": "string",
      "contactGroupName": "Ava Chen",
      "contactGroupUserEmails": [
        "ava@example.com"
      ],
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactGroupId` | string |  |
| `contactGroupName` | string |  |
| `contactGroupUserEmails` | array<string> |  |
| `response` | string |  |

## Native endpoint

Through the native SendSafely API, this operation is `PUT /package/:packageId/group/:groupId/` (base URL `https://app.sendsafely.com/api/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-contact-group-to-package.md) for the provider-specific parameters and requirements.

