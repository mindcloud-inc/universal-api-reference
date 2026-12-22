# Zoho Webinar: Update Poll

Updates an existing webinar poll in Zoho Webinar.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoWebinar/actions/update-poll/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Webinar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoWebinar/actions/update-poll/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "{{credentials.organizationId}}",
    "pollId": "string",
    "webinarKey": "string",
    "poll": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoWebinar/actions/update-poll/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "{{credentials.organizationId}}",
      "pollId": "string",
      "webinarKey": "string",
      "poll": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | Default: `{{credentials.organizationId}}`. |
| `pollId` | string | yes |  |
| `webinarKey` | string | yes |  |
| `instanceId` | string | no |  |
| `poll` | object | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "poll": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `poll` | object |  |

## Native endpoint

Through the native Zoho Webinar API, this operation is `PUT /meeting/api/v2/:organizationId/poll/:pollId` (base URL `https://webinar.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-poll.md) for the provider-specific parameters and requirements.

