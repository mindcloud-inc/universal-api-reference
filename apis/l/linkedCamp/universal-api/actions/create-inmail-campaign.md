# LinkedCamp: Create InMail Campaign



```
POST https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/create-inmail-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkedCamp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/create-inmail-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "string",
    "subject1": "string",
    "content1": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/create-inmail-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "string",
      "subject1": "string",
      "content1": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes | Campaign title. |
| `url` | string | no | Optional LinkedIn search URL used as the campaign source. |
| `subject1` | string | yes | First InMail subject. |
| `content1` | string | yes | First InMail message. |
| `subject2` | string | no | Optional second InMail subject. |
| `content2` | string | no | Optional second InMail message. |
| `subject3` | string | no | Optional third InMail subject. |
| `content3` | string | no | Optional third InMail message. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignId": "string",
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
| `campaignId` | string | Created campaign identifier. |
| `message` | string | LinkedCamp status message. |
| `success` | boolean | Whether LinkedCamp created the campaign successfully. |

## Native endpoint

Through the native LinkedCamp API, this operation is `POST /campaigns` (base URL `https://api.linkedcamp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-inmail-campaign.md) for the provider-specific parameters and requirements.

