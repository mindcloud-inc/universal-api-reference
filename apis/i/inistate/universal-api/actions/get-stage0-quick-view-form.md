# Inistate: Get Stage0 Quick View Form

Retrieves the Stage0 quick-view form from Inistate.

```
POST https://connect.mindcloud.co/v2/universal/apps/inistate/actions/get-stage0-quick-view-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Inistate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inistate/actions/get-stage0-quick-view-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entryId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inistate/actions/get-stage0-quick-view-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entryId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entryId` | number | yes | Entry to load into the quick-view form. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "classificationForm": {},
      "complexity": 1,
      "footer": {},
      "formChanges": [
        {}
      ],
      "header": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classificationForm` | object | Provider form design payload. |
| `complexity` | number | Provider complexity flag. |
| `footer` | object | Form footer metadata including available standards and states. |
| `formChanges` | array<object> | Provider form change list. |
| `header` | object | Form header metadata. |

## Native endpoint

Through the native Inistate API, this operation is `POST /api/activity/form` (base URL `https://api.inistate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stage0-quick-view-form.md) for the provider-specific parameters and requirements.

