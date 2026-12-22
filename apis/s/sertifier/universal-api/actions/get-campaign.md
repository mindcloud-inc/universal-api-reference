# Sertifier: Get Campaign

Retrieves a campaign from a Sertifier workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/sertifier/actions/get-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sertifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sertifier/actions/get-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaign_id": "Campaign ID"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sertifier/actions/get-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaign_id": "Campaign ID"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaign_id` | string | yes | Example: `Campaign ID`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "badgeId": {},
      "createDate": "string",
      "designId": "string",
      "detailId": "string",
      "emailFromAddress": {},
      "emailFromName": "ava@example.com",
      "emailSubject": "ava@example.com",
      "emailTemplateId": "ava@example.com",
      "id": "string",
      "privateCampaign": true,
      "status": 1,
      "title": "string",
      "updateDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `badgeId` | object |  |
| `createDate` | string |  |
| `designId` | string |  |
| `detailId` | string |  |
| `emailFromAddress` | object |  |
| `emailFromName` | string |  |
| `emailSubject` | string |  |
| `emailTemplateId` | string |  |
| `id` | string |  |
| `privateCampaign` | boolean |  |
| `status` | number |  |
| `title` | string |  |
| `updateDate` | string |  |

## Native endpoint

Through the native Sertifier API, this operation is `GET /campaign/:campaign_id` (base URL `https://b2b.sertifier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign.md) for the provider-specific parameters and requirements.

