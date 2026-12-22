# Easymailing: Get Subscription Form Publishing Info

Retrieves subscription form publishing info from Easymailing.

```
POST https://connect.mindcloud.co/v2/universal/apps/easymailing/actions/get-subscription-form-publishing-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easymailing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easymailing/actions/get-subscription-form-publishing-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "audienceUuid": "string",
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easymailing/actions/get-subscription-form-publishing-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "audienceUuid": "string",
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `audienceUuid` | string | yes | Audience UUID. |
| `uuid` | string | yes | Form UUID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Easymailing API returns.

## Native endpoint

Through the native Easymailing API, this operation is `GET /audiences/{{audienceUuid}}/suscription_forms/{{uuid}}/publishing-info` (base URL `https://api.easymailing.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscription-form-publishing-info.md) for the provider-specific parameters and requirements.

