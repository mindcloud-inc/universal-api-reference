# Hey Reach: Get Campaign

Retrieves a campaign from Hey Reach.

```
POST https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hey Reach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignAccountIds": [
        1
      ],
      "creationTime": "string",
      "excludeContactedFromSenderInOtherCampaign": true,
      "excludeHasOtherAccConversations": true,
      "excludeInOtherCampaigns": true,
      "excludeListId": "string",
      "id": 1,
      "linkedInUserListId": 1,
      "linkedInUserListName": "https://example.com",
      "name": "Ava Chen",
      "organizationUnitId": 1,
      "progressStats": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignAccountIds` | array<number> |  |
| `creationTime` | string |  |
| `excludeContactedFromSenderInOtherCampaign` | boolean |  |
| `excludeHasOtherAccConversations` | boolean |  |
| `excludeInOtherCampaigns` | boolean |  |
| `excludeListId` | string |  |
| `id` | number |  |
| `linkedInUserListId` | number |  |
| `linkedInUserListName` | string |  |
| `name` | string |  |
| `organizationUnitId` | number |  |
| `progressStats` | object |  |
| `status` | string |  |

## Native endpoint

Through the native Hey Reach API, this operation is `GET /api/public/campaign/GetById` (base URL `https://api.heyreach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign.md) for the provider-specific parameters and requirements.

