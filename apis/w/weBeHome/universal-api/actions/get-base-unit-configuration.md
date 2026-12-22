# WeBeHome: Get Base Unit Configuration



```
POST https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-base-unit-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeBeHome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-base-unit-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "BaseUnitID": "18993"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-base-unit-configuration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "BaseUnitID": "18993"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `BaseUnitID` | string | yes | Base unit ID. Leave empty to return all base units the user can access. Default: `18993`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BUID": 1,
      "CAT": 1,
      "DESCR": "string",
      "GDESCR": "string",
      "GNO": 1,
      "SDESCR": "string",
      "SUID": 1,
      "SUTID": 1,
      "UNO": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BUID` | number |  |
| `CAT` | number |  |
| `DESCR` | string |  |
| `GDESCR` | string |  |
| `GNO` | number |  |
| `SDESCR` | string |  |
| `SUID` | number |  |
| `SUTID` | number |  |
| `UNO` | number |  |

## Native endpoint

Through the native WeBeHome API, this operation is `GET WebAPI.aspx` (base URL `https://webehome.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-base-unit-configuration.md) for the provider-specific parameters and requirements.

