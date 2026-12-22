# ServiceTitan: Get Well-Known GL Accounts

Retrieves the tenant's well-known General Ledger accounts (CreditCardPayable, UncategorizedExpense), resolved by the authoritative default-account mapping rather than by free-text account type.

```
GET https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/get-well-known-gl-accounts
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a ServiceTitan `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/get-well-known-gl-accounts?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/get-well-known-gl-accounts?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "creditCardPayableAccountId": {},
      "uncategorizedExpenseAccountId": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditCardPayableAccountId` | object |  |
| `uncategorizedExpenseAccountId` | object |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET accounting/v2/tenant/{{credentials.tenant}}/gl-accounts/well-known` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-well-known-gl-accounts.md) for the provider-specific parameters and requirements.

