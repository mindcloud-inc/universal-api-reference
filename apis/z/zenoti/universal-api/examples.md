# Zenoti Universal API Examples

These examples use the MindCloud API key and Zenoti connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Centers

This API retrieves an organization's list of active centers.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-centers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-centers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "additionalInfo": {
        "availableCategories": "string",
        "availableServices": "string",
        "canBook": true,
        "cancellationFeeDuration": 1,
        "categoriesAvailable": true,
        "centerAmenities": "string",
        "collectFeedback": "string",
        "cst": "string",
        "feedbackLabel": "string",
        "feedbackLink": "https://example.com",
        "isAddOnsAvailable": true,
        "isAutoPayEnabledAtCenter": true,
        "isCenterAmenitiesEnabled": true,
        "isGlobalTokenizationSupported": true,
        "servicesAvailable": true,
        "serviceTaxNo": "string",
        "tin": "string",
        "unavailableCategories": "string",
        "unavailableServices": "string",
        "vat": "string"
      },
      "addressInfo": {
        "address1": "string",
        "address2": "string",
        "city": "Ava Chen",
        "zipCode": "string"
      },
      "code": "string",
      "contactInfo": {
        "email": "ava@example.com",
        "phone1": {
          "countryId": 1,
          "displayNumber": "string",
          "number": "string"
        },
        "phone2": {
          "countryId": 1,
          "displayNumber": "string",
          "number": "string"
        }
      },
      "country": {
        "code": "string",
        "id": 1,
        "name": "Ava Chen",
        "nationality": "string",
        "phoneCode": 1
      },
      "cultureCodeAtCenter": "string",
      "currency": {
        "code": "string",
        "id": 1,
        "name": "Ava Chen",
        "symbol": "string"
      },
      "description": "string",
      "displayName": "Ava Chen",
      "enableParallelServicesAtCenter": true,
      "id": "string",
      "isFbeEnabled": true,
      "isHcCallCenter": true,
      "location": {
        "latitude": 1,
        "lattitude": 1,
        "longitude": 1,
        "timeZone": {
          "id": 1,
          "name": "Ava Chen",
          "standardName": "Ava Chen",
          "symbol": "string"
        }
      },
      "name": "Ava Chen",
      "onlineBookingStartDate": "2026-05-07T12:00:00.000Z",
      "settings": "string",
      "state": {
        "code": "string",
        "id": 1,
        "name": "Ava Chen",
        "shortName": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

See the full [List Centers action reference](actions/list-centers.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zenoti/latest/actions/list-centers).
