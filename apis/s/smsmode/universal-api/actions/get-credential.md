# smsmode: Get Credential



```
POST https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-credential/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smsmode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-credential/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "credentialId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-credential/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "credentialId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | Channel ID path parameter from the smsmode API route. |
| `credentialId` | string | yes | Credential ID path parameter from the smsmode API route. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archivePeriod": 1,
      "authorizedIps": [
        "string"
      ],
      "blocked": true,
      "channel": {
        "channelId": "string",
        "flow": "string",
        "name": "Ava Chen",
        "organisationId": "string",
        "type": "string"
      },
      "creationDate": "2026-05-07T12:00:00.000Z",
      "credentialId": "string",
      "email": "ava@example.com",
      "href": "string",
      "lastIpAddress": "string",
      "lastPasswordUpdateDate": "2026-05-07T12:00:00.000Z",
      "lastUseDate": "2026-05-07T12:00:00.000Z",
      "modificationDate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "roles": [
        "string"
      ],
      "state": "string",
      "twoFaEnabled": true,
      "twoFaType": "string",
      "type": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archivePeriod` | number |  |
| `authorizedIps[]` | string |  |
| `blocked` | boolean |  |
| `channel.channelId` | string |  |
| `channel.flow` | string |  |
| `channel.name` | string |  |
| `channel.organisationId` | string |  |
| `channel.type` | string |  |
| `creationDate` | date |  |
| `credentialId` | string |  |
| `email` | string |  |
| `href` | string |  |
| `lastIpAddress` | string |  |
| `lastPasswordUpdateDate` | date |  |
| `lastUseDate` | date |  |
| `modificationDate` | date |  |
| `name` | string |  |
| `roles[]` | string |  |
| `state` | string |  |
| `twoFaEnabled` | boolean |  |
| `twoFaType` | string |  |
| `type` | string |  |
| `value` | string |  |

## Native endpoint

Through the native smsmode API, this operation is `GET commons/v1/channels/:channelId/credentials/:credentialId` (base URL `https://rest.smsmode.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credential.md) for the provider-specific parameters and requirements.

