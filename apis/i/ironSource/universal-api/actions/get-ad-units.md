# ironSource: Get Ad Units

Retrieves ad units from ironSource.

```
POST https://connect.mindcloud.co/v2/universal/apps/ironSource/actions/get-ad-units/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ironSource `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ironSource/actions/get-ad-units/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ironSource/actions/get-ad-units/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appKey` | string | no | Application key as seen on the LevelPlay platform. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adFormat": "string",
      "hasAbTest": true,
      "isPaused": true,
      "mediationAdUnitId": "string",
      "mediationAdUnitName": "Ava Chen",
      "reward": {},
      "settings": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adFormat` | string | Ad format. |
| `hasAbTest` | boolean | Whether the ad unit has an A/B test. |
| `isPaused` | boolean | Whether the ad unit is paused. |
| `mediationAdUnitId` | string | Mediation ad unit ID. |
| `mediationAdUnitName` | string | Mediation ad unit name. |
| `reward` | object | Reward configuration for rewarded ad units. |
| `settings` | array<object> | Ad unit settings, such as capping, pacing, banner refresh, and test group. |

## Native endpoint

Through the native ironSource API, this operation is `GET levelPlay/adUnits/v1/:appKey` (base URL `https://platform.ironsrc.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ad-units.md) for the provider-specific parameters and requirements.

