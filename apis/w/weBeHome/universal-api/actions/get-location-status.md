# WeBeHome: Get Location Status



```
POST https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-location-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeBeHome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-location-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "BaseUnitID": "18993",
    "ClusterID": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-location-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "BaseUnitID": "18993",
      "ClusterID": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `BaseUnitID` | string | yes | Location ID. If 0 or omitted, the first location the user can access is used. Default: `18993`. |
| `ClusterID` | string | yes | Cluster ID for the location when BaseUnitID is supplied. Default: `1`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `SubUnitID` | string | no | Optional device ID to limit the response to one accessory. |
| `Hash` | string | no | Last hash from previous return value, empty when none was received. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ActionSets": [
        {}
      ],
      "ActiveLocation": {},
      "AddDeviceListVersion": 1,
      "Created": "string",
      "Customer": {},
      "Hash": "string",
      "LatestAppVersion": "string",
      "Locations": [
        {}
      ],
      "MenuSetting": "string",
      "ShowInMain": 1,
      "Status": 1,
      "Types": [
        {}
      ],
      "User": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ActionSets` | array<object> |  |
| `ActiveLocation` | object |  |
| `AddDeviceListVersion` | number |  |
| `Created` | string |  |
| `Customer` | object |  |
| `Hash` | string |  |
| `LatestAppVersion` | string |  |
| `Locations` | array<object> |  |
| `MenuSetting` | string |  |
| `ShowInMain` | number |  |
| `Status` | number |  |
| `Types` | array<object> |  |
| `User` | object |  |

## Native endpoint

Through the native WeBeHome API, this operation is `POST OpenAPIservice.svc/Location/GetStatus3` (base URL `https://webehome.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-location-status.md) for the provider-specific parameters and requirements.

