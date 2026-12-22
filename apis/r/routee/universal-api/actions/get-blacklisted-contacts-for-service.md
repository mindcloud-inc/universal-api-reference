# Routee: Get blacklisted contacts for service

Retrieves blacklisted contacts for service from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-blacklisted-contacts-for-service/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-blacklisted-contacts-for-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "service": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-blacklisted-contacts-for-service/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "service": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `service` | string | yes | The service (Sms, Voice, Viber, TwoStep) to get the blacklisted contacts for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blacklistedServices": [
        [
          "string"
        ]
      ],
      "country": "string",
      "firstName": "Ava",
      "groups": [
        [
          "string"
        ]
      ],
      "id": "string",
      "labels": [
        [
          "string"
        ]
      ],
      "lastName": "Chen",
      "mobile": "string",
      "vip": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blacklistedServices[]` | array<string> |  |
| `country` | string |  |
| `firstName` | string |  |
| `groups[]` | array<string> |  |
| `id` | string |  |
| `labels[]` | array |  |
| `lastName` | string |  |
| `mobile` | string |  |
| `vip` | boolean |  |

## Native endpoint

Through the native Routee API, this operation is `GET /contacts/my/blacklist/:service` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-blacklisted-contacts-for-service.md) for the provider-specific parameters and requirements.

