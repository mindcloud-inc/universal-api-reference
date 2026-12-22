# BotHunter: Clear User Variable

Deletes the value of a BotHunter user variable.

```
POST https://connect.mindcloud.co/v2/universal/apps/botHunter/actions/clear-user-variable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BotHunter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botHunter/actions/clear-user-variable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "varId": "607d97c6a01c6a25972ed95e",
    "uid": "102036383"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botHunter/actions/clear-user-variable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "varId": "607d97c6a01c6a25972ed95e",
      "uid": "102036383"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `varId` | string | yes | ID of the BotHunter user variable to clear. Example: `607d97c6a01c6a25972ed95e`. |
| `uid` | string | yes | User ID in the social network or messenger channel. Example: `102036383`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "success": true,
      "uid": "string",
      "varId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider message, when returned. |
| `success` | boolean | Whether BotHunter accepted the clear-user-variable request. |
| `uid` | string | Social or messenger user ID used in the request. |
| `varId` | string | BotHunter user variable ID used in the request. |

## Native endpoint

Through the native BotHunter API, this operation is `POST /vars/clear` (base URL `https://smm.targethunter.ru/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/clear-user-variable.md) for the provider-specific parameters and requirements.

