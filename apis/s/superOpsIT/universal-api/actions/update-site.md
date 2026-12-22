# SuperOps IT: Update Site



```
POST https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/update-site/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperOps IT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/update-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "name": "Ava Chen",
    "working24x7": true,
    "timezoneCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/update-site/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "name": "Ava Chen",
      "working24x7": true,
      "timezoneCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ID of the site to update. |
| `name` | string | yes | The site name. |
| `working24x7` | boolean | yes | Whether the site works 24x7. |
| `timezoneCode` | string | yes | The IANA timezone code for the site. |
| `contactNumber` | string | no | The site contact number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "updateSite": {
        "address": {
          "addressId": "string",
          "countryCode": "string"
        },
        "contactNumber": "string",
        "id": "string",
        "name": "Ava Chen",
        "timezoneCode": "string",
        "working24x7": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `updateSite.address.addressId` | string |  |
| `updateSite.address.countryCode` | string |  |
| `updateSite.contactNumber` | string |  |
| `updateSite.id` | string |  |
| `updateSite.name` | string |  |
| `updateSite.timezoneCode` | string |  |
| `updateSite.working24x7` | boolean |  |

## Native endpoint

Through the native SuperOps IT API, this operation is `POST /it` (base URL `https://api.superops.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-site.md) for the provider-specific parameters and requirements.

