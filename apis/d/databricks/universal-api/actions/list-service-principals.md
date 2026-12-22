# Databricks: List Service Principals

Retrieves service principals from the Databricks account.

```
POST https://connect.mindcloud.co/v2/universal/apps/databricks/actions/list-service-principals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Databricks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/databricks/actions/list-service-principals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/databricks/actions/list-service-principals/run', {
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
| `attributes` | string | no | Comma-separated list of attributes to return in response. |
| `count` | number | no | Desired number of results per page. Default is 10000. |
| `excludedattributes` | string | no | Comma-separated list of attributes to exclude in response. |
| `filter` | string | no | Query by which the results have to be filtered. Supported operators are equals(`eq`), contains(`co`), starts with(`sw`) and not equals(`ne`). Additionally, simple expressions can be formed using logical operators - `and` and `or`. The [SCIM RFC](https://tools.ietf.org/html/rfc7644#section-3.4.2.2) has more details but we currently only support simple expressions. |
| `sortby` | string | no | Attribute to sort the results. |
| `sortorder` | string | no | The order to sort the results. |
| `startindex` | number | no | Specifies the index of the first result. First item is number 1. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account_id": "string",
      "active": true,
      "applicationId": "string",
      "displayName": "Ava Chen",
      "externalId": "string",
      "id": "string",
      "roles": [
        {
          "$ref": "string",
          "display": "string",
          "primary": true,
          "type": "string",
          "value": "string"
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
| `account_id` | string | Databricks account ID |
| `active` | boolean | If this user is active |
| `applicationId` | string | UUID relating to the service principal |
| `displayName` | string | String that represents a concatenation of given and family names. |
| `externalId` | string |  |
| `id` | string | Databricks service principal ID. |
| `roles` | array<string> | Indicates if the group has the admin role. |
| `roles[].$ref` | string |  |
| `roles[].display` | string |  |
| `roles[].primary` | boolean |  |
| `roles[].type` | string |  |
| `roles[].value` | string |  |

## Native endpoint

Through the native Databricks API, this operation is `GET /api/2.0/accounts/{{credentials.accountId}}/scim/v2/ServicePrincipals` (base URL `https://accounts.cloud.databricks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-service-principals.md) for the provider-specific parameters and requirements.

