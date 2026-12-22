# SeaX: Download Auto Dialer Campaign Contact Template

Retrieves a contact template for a SeaX auto dialer campaign.

```
POST https://connect.mindcloud.co/v2/universal/apps/seaX/actions/download-auto-dialer-campaign-contact-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeaX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaX/actions/download-auto-dialer-campaign-contact-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seaX/actions/download-auto-dialer-campaign-contact-template/run', {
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
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native SeaX API, this operation is `GET /auto_dialer_campaigns/{auto_dialer_campaign_id}/download_contact_template` (base URL `https://seax.seasalt.ai/seax-api/api/v1/workspace/{{credentials.workspaceId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-auto-dialer-campaign-contact-template.md) for the provider-specific parameters and requirements.

