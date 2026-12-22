# eSign Genie: Get Envelope Details

Retrieves envelope details from eSign Genie.

```
POST https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-envelope-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eSign Genie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-envelope-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-envelope-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "folderId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | number | yes | The Foxit eSign envelope ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allFields": [
        {
          "fieldTagId": 1,
          "fieldType": "string"
        }
      ],
      "folder": {
        "documentsList": [
          {
            "documentId": 1
          }
        ],
        "envelopeStatus": "string",
        "folderDocumentIds": [
          1
        ],
        "folderId": 1,
        "folderName": "Ava Chen",
        "folderRecipientParties": [
          {
            "partyId": 1
          }
        ],
        "folderStatus": "string"
      },
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allFields[].fieldTagId` | number |  |
| `allFields[].fieldType` | string |  |
| `folder.documentsList[].documentId` | number |  |
| `folder.envelopeStatus` | string |  |
| `folder.folderDocumentIds[]` | number |  |
| `folder.folderId` | number |  |
| `folder.folderName` | string |  |
| `folder.folderRecipientParties[].partyId` | number |  |
| `folder.folderStatus` | string |  |
| `result` | string |  |

## Native endpoint

Through the native eSign Genie API, this operation is `GET /folders/myfolder` (base URL `https://na1.foxitesign.foxit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-envelope-details.md) for the provider-specific parameters and requirements.

