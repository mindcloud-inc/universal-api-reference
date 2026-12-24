# ServiceTitan: Update Location



```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address.street": "123 Main St",
    "customFields[].typeId": 1,
    "externalData.externalData[].key": "siteCode",
    "locationId": 1,
    "address.unit": "Suite 200",
    "customFields[].value": "string",
    "externalData.applicationGuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "address.city": "Austin",
    "externalData.externalData[]": [
      {}
    ],
    "address.state": "TX",
    "address.zip": "78701",
    "address.country": "US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-location/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address.street": "123 Main St",
      "customFields[].typeId": 1,
      "externalData.externalData[].key": "siteCode",
      "locationId": 1,
      "address.unit": "Suite 200",
      "customFields[].value": "string",
      "externalData.applicationGuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "address.city": "Austin",
      "externalData.externalData[]": [{}],
      "address.state": "TX",
      "address.zip": "78701",
      "address.country": "US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address.street` | string | yes | Example: `123 Main St`. |
| `customFields[].typeId` | list<number> | yes |  |
| `externalData.externalData[].key` | string | yes | Example: `siteCode`. |
| `externalData.patchMode` | list<string> | no | Replace is the default and removes omitted keys. Merge keeps omitted keys and deletes keys sent with a null value. One of: `Merge`, `Replace`. |
| `locationId` | list<number> | yes | The ServiceTitan location to update. |
| `address.unit` | string | yes | Example: `Suite 200`. |
| `customerId` | list<number> | no |  |
| `customFields[].value` | string | yes |  |
| `externalData.applicationGuid` | string | yes | Use the GUID of the application that owns these entries. Example: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. |
| `externalData.externalData[].value` | string | no | Example: `WH-01`. |
| `address.city` | string | yes | Example: `Austin`. |
| `externalData.externalData[]` | array<object> | yes |  |
| `name` | string | no | Example: `North Warehouse`. |
| `address` | object | no | When changing the address, include street, unit, city, state, ZIP and country. |
| `address.state` | string | yes | Example: `TX`. |
| `active` | boolean | no | Set to false to deactivate the location. |
| `address.zip` | string | yes | Example: `78701`. |
| `address.country` | string | yes | Example: `US`. |
| `taxZoneId` | number | no |  |
| `address.latitude` | number | no | Example: `30.2672`. |
| `customFields[]` | array<object> | no | Supply all custom fields to keep. ServiceTitan removes omitted fields from the location. |
| `address.longitude` | number | no | Example: `-97.7431`. |
| `tagTypeIds` | list<number> | no | Supply every tag to keep. An empty list removes all tags. Accepts multiple values as an array. |
| `invoiceSignaturesRequired` | boolean | no | Changing this setting also affects scheduled jobs at this location. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `externalData` | object | no | Include the application GUID and the list of entries together. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ServiceTitan API returns.

## Native endpoint

Through the native ServiceTitan API, this operation is `PATCH crm/v2/tenant/{{credentials.tenant}}/locations/:id` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-location.md) for the provider-specific parameters and requirements.

