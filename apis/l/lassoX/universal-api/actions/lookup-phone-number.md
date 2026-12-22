# Lasso X: Lookup Phone Number

Finds a phone number in Lasso X by number.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/lookup-phone-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/lookup-phone-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phone_number": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/lookup-phone-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phone_number": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phone_number` | string | yes | Phone number to look up. |
| `include_company` | boolean | no | Whether to include company details in the phone lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "added": "2026-05-07T12:00:00.000Z",
          "address1": "string",
          "city": "string",
          "company": {
            "companyType": "string",
            "employeeCount": 1,
            "localIdentifier": "string",
            "places": [
              {
                "lassoId": "string"
              }
            ],
            "primaryIndustry": "string",
            "statusCode": "string"
          },
          "cvr": 1,
          "lassoId": "string",
          "organizationName": "Ava Chen",
          "personFirstName": "Ava",
          "personLastName": "Chen",
          "postalCode": 1,
          "supplier": "string",
          "telephoneNumber": 1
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
| `[].added` | date |  |
| `[].address1` | string |  |
| `[].city` | string |  |
| `[].company.companyType` | string |  |
| `[].company.employeeCount` | number |  |
| `[].company.localIdentifier` | string |  |
| `[].company.places[].lassoId` | string |  |
| `[].company.primaryIndustry` | string |  |
| `[].company.statusCode` | string |  |
| `[].cvr` | number |  |
| `[].lassoId` | string |  |
| `[].organizationName` | string |  |
| `[].personFirstName` | string |  |
| `[].personLastName` | string |  |
| `[].postalCode` | number |  |
| `[].supplier` | string |  |
| `[].telephoneNumber` | number |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /data/teledata/:phoneNumber` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-phone-number.md) for the provider-specific parameters and requirements.

