# Recommand: Verify Recipient

Verifies a recipient in the Recommand directory.

```
POST https://connect.mindcloud.co/v2/universal/apps/recommand/actions/verify-recipient/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recommand `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/verify-recipient/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "peppoladdress": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/verify-recipient/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "peppoladdress": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includebusinesscard` | boolean | no | If true, fetches the business card from the SMP for company name and country. |
| `includeendpointdetails` | boolean | no | If true, fetches endpoint details for all supported document types. |
| `peppoladdress` | string | yes | The Peppol address of the recipient to verify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyName": "Ava Chen",
      "countryCode": "string",
      "isValid": true,
      "serviceMetadataReferences": [
        "string"
      ],
      "smpHostnames": [
        "Ava Chen"
      ],
      "smpUrl": "https://example.com",
      "success": true,
      "supportedDocuments": [
        {
          "certificateExpiry": "string",
          "docTypeId": "string",
          "name": "Ava Chen",
          "serviceEndpoint": "string",
          "serviceProvider": "string",
          "technicalContact": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyName` | string |  |
| `countryCode` | string |  |
| `isValid` | boolean |  |
| `serviceMetadataReferences` | array<string> |  |
| `smpHostnames` | array<string> |  |
| `smpUrl` | string |  |
| `success` | boolean |  |
| `supportedDocuments` | array<object> |  |
| `supportedDocuments[].certificateExpiry` | string |  |
| `supportedDocuments[].docTypeId` | string |  |
| `supportedDocuments[].name` | string |  |
| `supportedDocuments[].serviceEndpoint` | string |  |
| `supportedDocuments[].serviceProvider` | string |  |
| `supportedDocuments[].technicalContact` | string |  |

## Native endpoint

Through the native Recommand API, this operation is `POST /api/v1/verify` (base URL `https://app.recommand.eu`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/verify-recipient.md) for the provider-specific parameters and requirements.

