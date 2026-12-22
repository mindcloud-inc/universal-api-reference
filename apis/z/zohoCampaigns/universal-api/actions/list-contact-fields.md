# Zoho Campaigns: List Contact Fields

Retrieves all contact fields from Zoho Campaigns.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-contact-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Campaigns `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-contact-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-contact-fields/run', {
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
      "blockLabel": "string",
      "blockSequence": 1,
      "displayName": "Ava Chen",
      "fieldDisplayName": "Ava Chen",
      "fieldId": 1,
      "fieldName": "Ava Chen",
      "isMandatory": true,
      "isOtheruserField": true,
      "maxlength": 1,
      "no": 1,
      "sequence": 1,
      "type": "string",
      "uitype": "string",
      "values": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blockLabel` | string |  |
| `blockSequence` | number |  |
| `displayName` | string |  |
| `fieldDisplayName` | string |  |
| `fieldId` | number |  |
| `fieldName` | string |  |
| `isMandatory` | boolean |  |
| `isOtheruserField` | boolean |  |
| `maxlength` | number |  |
| `no` | number |  |
| `sequence` | number |  |
| `type` | string |  |
| `uitype` | string |  |
| `values` | string |  |

## Native endpoint

Through the native Zoho Campaigns API, this operation is `GET /contact/allfields` (base URL `https://campaigns.zoho.com/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-fields.md) for the provider-specific parameters and requirements.

