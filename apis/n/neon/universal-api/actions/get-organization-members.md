# Neon: Retrieve organization members details

Retrieves organization members from Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-organization-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-organization-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "org_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-organization-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "org_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `org_id` | string | yes | Neon API parameter org_id |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sort_by` | list | no | Neon API parameter sort_by One of: `0`, `1`, `2`. |
| `sort_order` | list | no | Neon API parameter sort_order One of: `0`, `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "members": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `members` | array<object> |  |
| `pagination` | object |  |

## Native endpoint

Through the native Neon API, this operation is `GET /organizations/:org_id/members` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-members.md) for the provider-specific parameters and requirements.

