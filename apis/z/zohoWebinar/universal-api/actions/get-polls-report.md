# Zoho Webinar: Get Polls Report

Retrieves poll report entries from Zoho Webinar.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoWebinar/actions/get-polls-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Webinar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoWebinar/actions/get-polls-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "{{credentials.organizationId}}",
    "webinarKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoWebinar/actions/get-polls-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "{{credentials.organizationId}}",
      "webinarKey": "string"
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
| `index` | number | no |  |
| `count` | number | no |  |
| `webinarKey` | string | yes |  |
| `instanceId` | string | no |  |
| `category` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {},
      "pollData": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta` | object |  |
| `pollData` | array<object> |  |

## Native endpoint

Through the native Zoho Webinar API, this operation is `GET /meeting/api/v2/:organizationId/report/poll` (base URL `https://webinar.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-polls-report.md) for the provider-specific parameters and requirements.

