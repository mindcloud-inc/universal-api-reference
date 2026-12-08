# Xcelerator: Get Service Types



```
GET https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-service-types
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Xcelerator `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-service-types?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-service-types?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountNumber` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountNo": "string",
      "addMinutesPerMile": 1,
      "deliveryPadding": 1,
      "details": "string",
      "fixedDeliveryTime": "string",
      "holidayFromTime": "string",
      "holidayOrderBy": "string",
      "holidayToTime": "string",
      "maximumMileage": 1,
      "onHolidays": true,
      "onSaturdays": true,
      "onSundays": true,
      "onWeekdays": true,
      "pickupPadding": 1,
      "saturdayFromTime": "string",
      "saturdayOrderBy": "string",
      "saturdayToTime": "string",
      "secondaryServiceId": 1,
      "serviceDuration": 1,
      "serviceId": 1,
      "serviceName": "Ava Chen",
      "sundayFromTime": "string",
      "sundayOrderBy": "string",
      "sundayToTime": "string",
      "weekdayFromTime": "string",
      "weekdayOrderBy": "string",
      "weekdayToTime": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountNo` | string |  |
| `addMinutesPerMile` | number |  |
| `deliveryPadding` | number |  |
| `details` | string |  |
| `fixedDeliveryTime` | string |  |
| `holidayFromTime` | string |  |
| `holidayOrderBy` | string |  |
| `holidayToTime` | string |  |
| `maximumMileage` | number |  |
| `onHolidays` | boolean |  |
| `onSaturdays` | boolean |  |
| `onSundays` | boolean |  |
| `onWeekdays` | boolean |  |
| `pickupPadding` | number |  |
| `saturdayFromTime` | string |  |
| `saturdayOrderBy` | string |  |
| `saturdayToTime` | string |  |
| `secondaryServiceId` | number |  |
| `serviceDuration` | number |  |
| `serviceId` | number |  |
| `serviceName` | string |  |
| `sundayFromTime` | string |  |
| `sundayOrderBy` | string |  |
| `sundayToTime` | string |  |
| `weekdayFromTime` | string |  |
| `weekdayOrderBy` | string |  |
| `weekdayToTime` | string |  |

## Native endpoint

Through the native Xcelerator API, this operation is `GET v2/ServiceType/GetServiceTypes` (base URL `{{credentials.baseURL}}/Axis/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-service-types.md) for the provider-specific parameters and requirements.

