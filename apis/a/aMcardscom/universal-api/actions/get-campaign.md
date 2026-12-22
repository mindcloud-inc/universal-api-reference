# AMcards.com: Get Campaign

Retrieves a specific campaign from AMcards.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/get-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AMcards.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/get-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/get-campaign/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | number | no | AMcards campaign identifier from the `/campaign/` resource URI. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignCost": 1,
      "dripCount": 1,
      "hasAnniversaryDrip": true,
      "hasBirthdayDrip": true,
      "id": 1,
      "isCampaignWizardCampaign": true,
      "owner": "string",
      "resourceUri": "string",
      "sendEvenIfDuplicate": true,
      "title": "string",
      "uniqueId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignCost` | number |  |
| `dripCount` | number |  |
| `hasAnniversaryDrip` | boolean |  |
| `hasBirthdayDrip` | boolean |  |
| `id` | number |  |
| `isCampaignWizardCampaign` | boolean |  |
| `owner` | string |  |
| `resourceUri` | string |  |
| `sendEvenIfDuplicate` | boolean |  |
| `title` | string |  |
| `uniqueId` | string |  |

## Native endpoint

Through the native AMcards.com API, this operation is `GET /campaign/:campaignId/` (base URL `https://amcards.com/.api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign.md) for the provider-specific parameters and requirements.

