# Viewpoint Vista: Get Service Site by SMServiceSiteID

Represents Info, Serviceable Items, Contacts and Notes tabs data found in Viewpoint® Vista™ SM Service Site program.

```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/get-service-site-by-sm-service-site-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/get-service-site-by-sm-service-site-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "SMServiceSiteID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/get-service-site-by-sm-service-site-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "SMServiceSiteID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `SMServiceSiteID` | string | yes | The SMCustomerID portion of the key used to identify the object. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewpoint Vista API returns.

## Native endpoint

Through the native Viewpoint Vista API, this operation is `GET v1/direct/subscribers/:subscriber_code/vista/sm/2/data/service_sites/cache/id/:SMServiceSiteID` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-service-site-by-sm-service-site-id.md) for the provider-specific parameters and requirements.

