# Digit.ink: List Credentials



```
POST https://connect.mindcloud.co/v2/universal/apps/digitink/actions/list-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digit.ink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitink/actions/list-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "credentialTitle",
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitink/actions/list-credentials/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "credentialTitle",
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | list | yes | Digit.ink credential filter key. One of: `credentialTitle`, `credentialUuid`, `email`, `issued`, `name`, `templateName`, `templateUuid`. |
| `value` | string | yes | Digit.ink credential filter value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chain": "string",
      "credentialJsonUrl": "https://example.com",
      "credentialSubject": {},
      "credentialTitle": "string",
      "credentialType": "string",
      "credentialUuid": "string",
      "credentialVersion": "string",
      "currentStatus": "string",
      "id": "string",
      "isAddToLinkedInButtonShown": true,
      "isArchived": true,
      "isProfileAndDescriptionShown": true,
      "issued": "2026-05-07T12:00:00.000Z",
      "issuerUri": "string",
      "linkedCredentials": [
        {}
      ],
      "lmsUserId": "string",
      "mailingAddress": {},
      "password": "string",
      "printShipReqCount": 1,
      "productKey": "string",
      "shareSettings": {},
      "stackName": "Ava Chen",
      "templateName": "Ava Chen",
      "templateUuid": "string",
      "validFrom": "2026-05-07T12:00:00.000Z",
      "validUntil": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chain` | string |  |
| `credentialJsonUrl` | string |  |
| `credentialSubject` | object |  |
| `credentialTitle` | string |  |
| `credentialType` | string |  |
| `credentialUuid` | string |  |
| `credentialVersion` | string |  |
| `currentStatus` | string |  |
| `id` | string |  |
| `isAddToLinkedInButtonShown` | boolean |  |
| `isArchived` | boolean |  |
| `isProfileAndDescriptionShown` | boolean |  |
| `issued` | date |  |
| `issuerUri` | string |  |
| `linkedCredentials` | array<object> |  |
| `lmsUserId` | string |  |
| `mailingAddress` | object |  |
| `password` | string |  |
| `printShipReqCount` | number |  |
| `productKey` | string |  |
| `shareSettings` | object |  |
| `stackName` | string |  |
| `templateName` | string |  |
| `templateUuid` | string |  |
| `validFrom` | date |  |
| `validUntil` | date |  |

## Native endpoint

Through the native Digit.ink API, this operation is `GET /credentials` (base URL `https://app.digit.ink/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-credentials.md) for the provider-specific parameters and requirements.

