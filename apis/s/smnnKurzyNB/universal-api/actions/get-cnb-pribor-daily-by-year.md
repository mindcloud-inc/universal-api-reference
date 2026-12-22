# Směnné kurzy ČNB: Get CNB PRIBOR Daily by Year

Retrieves PRIBOR data for a year from Směnné kurzy ČNB.

```
POST https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnb-pribor-daily-by-year/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Směnné kurzy ČNB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnb-pribor-daily-by-year/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnb-pribor-daily-by-year/run', {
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
| `year` | number | no | Example: `2026`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pribs": [
        {
          "period": "string",
          "pribid": {},
          "pribor": 1,
          "validFor": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pribs[].period` | string |  |
| `pribs[].pribid` | object |  |
| `pribs[].pribor` | number |  |
| `pribs[].validFor` | string |  |

## Native endpoint

Through the native Směnné kurzy ČNB API, this operation is `GET /pribor/daily-year` (base URL `https://api.cnb.cz/cnbapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cnb-pribor-daily-by-year.md) for the provider-specific parameters and requirements.

