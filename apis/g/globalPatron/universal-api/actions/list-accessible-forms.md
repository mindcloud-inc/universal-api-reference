# Global Patron: List Accessible Forms

Lists accessible forms in Global Patron.

```
POST https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/list-accessible-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Global Patron `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/list-accessible-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/globalPatron/actions/list-accessible-forms/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "accessibleFormIdsAccountManagementAccess": [
        "string"
      ],
      "accessibleFormIdsEditAccess": [
        "string"
      ],
      "accessibleFormIdsFullReportingAccess": [
        "string"
      ],
      "results": [
        {
          "createdDateUtc": "2026-05-07T12:00:00.000Z",
          "formConfiguration": {
            "settings": {
              "formDescription": "string",
              "formName": "Ava Chen",
              "formSystemVersion": 1,
              "formType": "string"
            }
          },
          "id": "string",
          "modifiedDateUtc": "2026-05-07T12:00:00.000Z"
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
| `accessibleFormIdsAccountManagementAccess` | array<string> | Form ids with account-management access. |
| `accessibleFormIdsEditAccess` | array<string> | Form ids with edit access. |
| `accessibleFormIdsFullReportingAccess` | array<string> | Form ids with full reporting access. |
| `results` | array<object> | Forms available to the current account. |
| `results[].createdDateUtc` | date | Creation timestamp. |
| `results[].formConfiguration` | object | Basic form configuration. |
| `results[].formConfiguration.settings` | object | Basic form settings. |
| `results[].formConfiguration.settings.formDescription` | string | Form description. |
| `results[].formConfiguration.settings.formName` | string | Form name. |
| `results[].formConfiguration.settings.formSystemVersion` | number | Form system version. |
| `results[].formConfiguration.settings.formType` | string | Form type. |
| `results[].id` | string | Form identifier. |
| `results[].modifiedDateUtc` | date | Last modification timestamp. |

## Native endpoint

Through the native Global Patron API, this operation is `GET /api/restricted/user/form` (base URL `https://api.globalpatron.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-accessible-forms.md) for the provider-specific parameters and requirements.

