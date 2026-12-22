# Pushover: Validate User or Group



```
POST https://connect.mindcloud.co/v2/universal/apps/pushover/actions/validate-user-or-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pushover `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushover/actions/validate-user-or-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "user": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushover/actions/validate-user-or-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "user": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `user` | string | yes | User key or group key to validate. |
| `device` | string | no | Optional device name to validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "devices": [
        "string"
      ],
      "group": 1,
      "licenses": [
        "string"
      ],
      "request": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `devices` | array<string> | Active device names for the validated user. |
| `group` | number | Indicates whether the validated key is a group key. |
| `licenses` | array<string> | Licensed platforms for the validated account. |
| `request` | string | Pushover request identifier. |
| `status` | number | Validation status. Returns 1 for a valid target and 0 otherwise. |

## Native endpoint

Through the native Pushover API, this operation is `POST /users/validate.json` (base URL `https://api.pushover.net/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-user-or-group.md) for the provider-specific parameters and requirements.

