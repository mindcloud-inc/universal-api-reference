# xMatters: Get a subscription form

Retrieves a subscription form from your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-subscription-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-subscription-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-subscription-form/run', {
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
| `subscriptionFormId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "form": {
        "id": "string",
        "name": "Ava Chen"
      },
      "id": "string",
      "links": {
        "self": "https://example.com"
      },
      "name": "Ava Chen",
      "notificationDelay": 1,
      "oneWay": true,
      "plan": {
        "id": "string",
        "name": "Ava Chen"
      },
      "propertyDefinitions": {
        "count": 1,
        "data": [
          {
            "default": "string",
            "description": "string",
            "helpText": "string",
            "id": "string",
            "maximum": 1,
            "maxLength": 1,
            "minimum": 1,
            "minLength": 1,
            "name": "Ava Chen",
            "pattern": "string",
            "propertyType": "string",
            "units": "string",
            "validate": true
          }
        ],
        "total": 1
      },
      "roles": {
        "count": 1,
        "data": [
          {
            "id": "string",
            "name": "Ava Chen"
          }
        ],
        "total": 1
      },
      "scope": "string",
      "subscribeOthers": true,
      "targetDeviceNames": {
        "count": 1,
        "data": [
          {
            "description": "Ava Chen",
            "deviceType": "Ava Chen",
            "name": "Ava Chen"
          }
        ],
        "total": 1
      },
      "visibleTargetDeviceNames": {
        "count": 1,
        "data": [
          {
            "description": "Ava Chen",
            "deviceType": "Ava Chen",
            "name": "Ava Chen"
          }
        ],
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `description` | string |  |
| `form.id` | string |  |
| `form.name` | string |  |
| `id` | string |  |
| `links.self` | string |  |
| `name` | string |  |
| `notificationDelay` | number |  |
| `oneWay` | boolean |  |
| `plan.id` | string |  |
| `plan.name` | string |  |
| `propertyDefinitions.count` | number |  |
| `propertyDefinitions.data[].default` | string |  |
| `propertyDefinitions.data[].description` | string |  |
| `propertyDefinitions.data[].helpText` | string |  |
| `propertyDefinitions.data[].id` | string |  |
| `propertyDefinitions.data[].maximum` | number |  |
| `propertyDefinitions.data[].maxLength` | number |  |
| `propertyDefinitions.data[].minimum` | number |  |
| `propertyDefinitions.data[].minLength` | number |  |
| `propertyDefinitions.data[].name` | string |  |
| `propertyDefinitions.data[].pattern` | string |  |
| `propertyDefinitions.data[].propertyType` | string |  |
| `propertyDefinitions.data[].units` | string |  |
| `propertyDefinitions.data[].validate` | boolean |  |
| `propertyDefinitions.total` | number |  |
| `roles.count` | number |  |
| `roles.data[].id` | string |  |
| `roles.data[].name` | string |  |
| `roles.total` | number |  |
| `scope` | string |  |
| `subscribeOthers` | boolean |  |
| `targetDeviceNames.count` | number |  |
| `targetDeviceNames.data[].description` | string |  |
| `targetDeviceNames.data[].deviceType` | string |  |
| `targetDeviceNames.data[].name` | string |  |
| `targetDeviceNames.total` | number |  |
| `visibleTargetDeviceNames.count` | number |  |
| `visibleTargetDeviceNames.data[].description` | string |  |
| `visibleTargetDeviceNames.data[].deviceType` | string |  |
| `visibleTargetDeviceNames.data[].name` | string |  |
| `visibleTargetDeviceNames.total` | number |  |

## Native endpoint

Through the native xMatters API, this operation is `GET subscription-forms/{subscriptionFormId}` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-subscription-form.md) for the provider-specific parameters and requirements.

