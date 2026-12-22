# OneDesk: Get Organization Profile And Policy

Retrieves organization profile and policy from OneDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneDesk/actions/get-organization-profile-and-policy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneDesk/actions/get-organization-profile-and-policy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneDesk/actions/get-organization-profile-and-policy/run', {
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
      "dateFormat": "string",
      "defaultThreadVisibilityType": "string",
      "organizationName": "Ava Chen",
      "organizationUri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateFormat` | string |  |
| `defaultThreadVisibilityType` | string |  |
| `organizationName` | string |  |
| `organizationUri` | string |  |

## Native endpoint

Through the native OneDesk API, this operation is `GET /rest/public/organization/profileAndPolicy` (base URL `https://app.onedesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-profile-and-policy.md) for the provider-specific parameters and requirements.

