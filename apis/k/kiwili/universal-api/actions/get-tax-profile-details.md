# Kiwili: Get Tax Profile Details

Retrieves details for a tax profile in Kiwili.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-tax-profile-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwili `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-tax-profile-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tax_profile_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-tax-profile-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tax_profile_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tax_profile_id` | string | yes | The Kiwili tax profile ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Description": "string",
      "Id": 1,
      "IsActive": true,
      "IsDefaultTax": true,
      "IsGrossTax2": true,
      "Tax1": 1,
      "Tax1Label": "string",
      "Tax1Number": "string",
      "Tax2": 1,
      "Tax2Label": "string",
      "Tax2Number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Description` | string |  |
| `Id` | number |  |
| `IsActive` | boolean |  |
| `IsDefaultTax` | boolean |  |
| `IsGrossTax2` | boolean |  |
| `Tax1` | number |  |
| `Tax1Label` | string |  |
| `Tax1Number` | string |  |
| `Tax2` | number |  |
| `Tax2Label` | string |  |
| `Tax2Number` | string |  |

## Native endpoint

Through the native Kiwili API, this operation is `GET /taxprofile/:tax_profile_id` (base URL `https://mindcloud.kiwili.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tax-profile-details.md) for the provider-specific parameters and requirements.

