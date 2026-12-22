# PBX Yeastar: Get Menu Options

Retrieves menu options from PBX Yeastar.

```
POST https://connect.mindcloud.co/v2/universal/apps/pBXYeastar/actions/get-menu-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PBX Yeastar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pBXYeastar/actions/get-menu-options/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "menu": "extension"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pBXYeastar/actions/get-menu-options/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "menu": "extension"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `menu` | string | yes | Yeastar menu option category to query, such as extension, org_list, trunk, phonebook, queue, or conference. Example: `extension`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "errcode": 1,
      "errmsg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Menu option records. |
| `errcode` | number | Yeastar result code. 0 means success. |
| `errmsg` | string | Yeastar result message. |

## Native endpoint

Through the native PBX Yeastar API, this operation is `GET /system/get_menuoptions` (base URL `{{credentials.baseUrl}}/openapi/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-menu-options.md) for the provider-specific parameters and requirements.

