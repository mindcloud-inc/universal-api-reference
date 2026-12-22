# Inistate: Get Stage0 Create Form

Retrieves the Stage0 create form from Inistate.

```
POST https://connect.mindcloud.co/v2/universal/apps/inistate/actions/get-stage0-create-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Inistate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inistate/actions/get-stage0-create-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inistate/actions/get-stage0-create-form/run', {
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

Through the native Inistate API, this operation is `POST /api/activity/form` (base URL `https://api.inistate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stage0-create-form.md) for the provider-specific parameters and requirements.

