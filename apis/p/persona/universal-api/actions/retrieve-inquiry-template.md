# Persona: Retrieve Inquiry Template



```
POST https://connect.mindcloud.co/v2/universal/apps/persona/actions/retrieve-inquiry-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Persona `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/persona/actions/retrieve-inquiry-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inquiryTemplateId": "itmpl_5bfQzkXkK12o7bBh5W82YzuYv77M"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/persona/actions/retrieve-inquiry-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inquiryTemplateId": "itmpl_5bfQzkXkK12o7bBh5W82YzuYv77M"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inquiryTemplateId` | string | yes | Inquiry Template ID Example: `itmpl_5bfQzkXkK12o7bBh5W82YzuYv77M`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Persona API returns.

## Native endpoint

Through the native Persona API, this operation is `GET /inquiry-templates/[:inquiry-template-id]` (base URL `https://api.withpersona.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-inquiry-template.md) for the provider-specific parameters and requirements.

