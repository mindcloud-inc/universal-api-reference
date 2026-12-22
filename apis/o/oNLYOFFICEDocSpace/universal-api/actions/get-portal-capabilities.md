# ONLYOFFICE DocSpace: Get Portal Capabilities

Retrieves portal capabilities from ONLYOFFICE DocSpace.

```
POST https://connect.mindcloud.co/v2/universal/apps/oNLYOFFICEDocSpace/actions/get-portal-capabilities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ONLYOFFICE DocSpace `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oNLYOFFICEDocSpace/actions/get-portal-capabilities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oNLYOFFICEDocSpace/actions/get-portal-capabilities/run', {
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
      "identityServerEnabled": true,
      "ldapEnabled": true,
      "oauthEnabled": true,
      "providers": [
        "string"
      ],
      "ssoLabel": "string",
      "ssoUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `identityServerEnabled` | boolean |  |
| `ldapEnabled` | boolean |  |
| `oauthEnabled` | boolean |  |
| `providers[]` | string |  |
| `ssoLabel` | string |  |
| `ssoUrl` | string |  |

## Native endpoint

Through the native ONLYOFFICE DocSpace API, this operation is `GET /api/2.0/capabilities` (base URL `https://docspace-t0dtrp.onlyoffice.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-portal-capabilities.md) for the provider-specific parameters and requirements.

