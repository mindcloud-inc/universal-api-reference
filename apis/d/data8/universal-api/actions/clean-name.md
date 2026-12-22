# Data8: Clean Name

Cleanses a submitted name with Data8.

```
POST https://connect.mindcloud.co/v2/universal/apps/data8/actions/clean-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Data8 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/data8/actions/clean-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/data8/actions/clean-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | object | yes | Structured name data to cleanse. |
| `options` | object | no | Optional settings that control name cleansing behavior. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "FormalSalutation": "string",
      "Gender": "string",
      "InformalSalutation": "string",
      "Name": {
        "Forename": "Ava Chen",
        "Surname": "Ava Chen",
        "Title": "Ava Chen"
      },
      "Status": {
        "CreditsRemaining": 1,
        "ErrorMessage": "string",
        "Success": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `FormalSalutation` | string |  |
| `Gender` | string |  |
| `InformalSalutation` | string |  |
| `Name.Forename` | string |  |
| `Name.Surname` | string |  |
| `Name.Title` | string |  |
| `Status.CreditsRemaining` | number |  |
| `Status.ErrorMessage` | string |  |
| `Status.Success` | boolean |  |

## Native endpoint

Through the native Data8 API, this operation is `POST /NameCleansing/CleanName.json` (base URL `https://webservices.data-8.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/clean-name.md) for the provider-specific parameters and requirements.

