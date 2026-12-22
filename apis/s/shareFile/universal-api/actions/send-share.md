# ShareFile: Send Share



```
POST https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/send-share/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShareFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/send-share/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subject": "string",
    "Items[]": [
      "string"
    ],
    "Emails[]": [
      "ava@example.com"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/send-share/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subject": "string",
      "Items[]": ["string"],
      "Emails[]": ["ava@example.com"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subject` | string | yes | The email subject for the sent share. |
| `Items[]` | array<string> | yes | The list of item identifiers to include in the sent share. |
| `Emails[]` | array<string> | yes | The recipient email addresses for the sent share. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AliasID": "string",
      "CreationDate": "string",
      "ExpirationDate": "string",
      "HasSentMessage": true,
      "Id": "string",
      "IsPersistentLink": true,
      "IsViewOnly": true,
      "MaxDownloads": 1,
      "odata": {
        "metadata": "string",
        "type": "string"
      },
      "RequireLogin": true,
      "ShareAccessLevel": "string",
      "ShareAccessRight": {},
      "ShareSubType": "string",
      "ShareType": "string",
      "Title": "string",
      "TotalDownloads": 1,
      "Uri": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AliasID` | string | The ShareFile public alias identifier for the share. |
| `CreationDate` | string | The share creation timestamp. |
| `ExpirationDate` | string | The share expiration timestamp. |
| `HasSentMessage` | boolean | Whether the share has a sent message. |
| `Id` | string | The ShareFile share identifier. |
| `IsPersistentLink` | boolean | Whether the share is a persistent link. |
| `IsViewOnly` | boolean | Whether the share is view-only. |
| `MaxDownloads` | number | The maximum allowed downloads. |
| `odata.metadata` | string | The OData metadata URL for the returned share. |
| `odata.type` | string | The OData type for the returned share. |
| `RequireLogin` | boolean | Whether the share requires login. |
| `ShareAccessLevel` | string | The ShareFile access level for the share. |
| `ShareAccessRight` | object | The effective access rights for the share. |
| `ShareSubType` | string | The ShareFile share subtype. |
| `ShareType` | string | The ShareFile share type. |
| `Title` | string | The share title. |
| `TotalDownloads` | number | The total recorded downloads. |
| `Uri` | string | The share URL. |
| `url` | string | The API URL for the returned share. |

## Native endpoint

Through the native ShareFile API, this operation is `POST /Shares/Send` (base URL `https://{{credentials.accessTokenRequest.subdomain}}.{{credentials.accessTokenRequest.apicp}}/sf/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-share.md) for the provider-specific parameters and requirements.

