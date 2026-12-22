# Plumsail Documents: Get Profile Info

Retrieves profile information from Plumsail Documents.

```
POST https://connect.mindcloud.co/v2/universal/apps/plumsailDocuments/actions/get-profile-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Plumsail Documents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plumsailDocuments/actions/get-profile-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plumsailDocuments/actions/get-profile-info/run', {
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
      "email": "ava@example.com",
      "licenseInfo": {},
      "licenseStatus": "string",
      "name": "Ava Chen",
      "shortUserId": "string",
      "teamName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `licenseInfo` | object |  |
| `licenseStatus` | string |  |
| `name` | string |  |
| `shortUserId` | string |  |
| `teamName` | string |  |

## Native endpoint

Through the native Plumsail Documents API, this operation is `GET /api/v2/user/Profiles/me` (base URL `https://us-api.plumsail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profile-info.md) for the provider-specific parameters and requirements.

