# Maildrip: Modify contacts by adding them to specified groups and optionally to a campaign.



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/modify-contacts-by-adding-them-to-specified-groups-and-optionally-to-a-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/modify-contacts-by-adding-them-to-specified-groups-and-optionally-to-a-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/modify-contacts-by-adding-them-to-specified-groups-and-optionally-to-a-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | ID of the group to modify contacts in. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native Maildrip API, this operation is `POST /api/v1/contacts/modify/{groupId}` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/modify-contacts-by-adding-them-to-specified-groups-and-optionally-to-a-campaign.md) for the provider-specific parameters and requirements.

