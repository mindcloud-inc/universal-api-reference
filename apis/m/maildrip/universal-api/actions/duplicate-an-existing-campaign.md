# Maildrip: Duplicate an existing campaign



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/duplicate-an-existing-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/duplicate-an-existing-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/duplicate-an-existing-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | ID of the campaign to duplicate |
| `newName` | string | no | Custom name for the duplicated campaign (1-100 characters). Defaults to "{originalName} (Copy)". |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign": {},
      "duplicatedEmailsCount": 1,
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign` | object | The newly created campaign |
| `duplicatedEmailsCount` | number | Number of emails duplicated |
| `message` | string |  |

## Native endpoint

Through the native Maildrip API, this operation is `POST /api/v1/campaigns/{campaignId}/duplicate` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/duplicate-an-existing-campaign.md) for the provider-specific parameters and requirements.

