# <img src="https://images.mindcloud.co/apps/icons/lob_1773846395659.png" alt="Lob logo" width="28" height="28"> Lob: Universal API

Send direct mail, verify addresses, and manage Lob mailpieces.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lob/latest
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lob.com
- **Vendor API docs:** https://docs.lob.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Addresses](actions/list-addresses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lob/actions/list-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (27)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Address](actions/create-address.md) | create |  |
| [Delete Address](actions/delete-address.md) | delete |  |
| [List Addresses](actions/list-addresses.md) | read |  |
| [Retrieve Address](actions/retrieve-address.md) | read |  |

### Bank Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bank Account](actions/create-bank-account.md) | create |  |
| [Delete Bank Account](actions/delete-bank-account.md) | delete |  |
| [List Bank Accounts](actions/list-bank-accounts.md) | read |  |
| [Retrieve Bank Account](actions/retrieve-bank-account.md) | read |  |
| [Verify Bank Account](actions/verify-bank-account.md) | update |  |

### Check

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Check](actions/cancel-check.md) | delete |  |
| [Create Check](actions/create-check.md) | create |  |
| [List Checks](actions/list-checks.md) | read |  |
| [Retrieve Check](actions/retrieve-check.md) | read |  |

### International Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Verify International Addresses](actions/bulk-verify-international-addresses.md) | create |  |
| [Verify International Address](actions/verify-international-address.md) | create |  |

### Letter

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Letter](actions/cancel-letter.md) | delete |  |
| [Create Letter](actions/create-letter.md) | create |  |
| [List Letters](actions/list-letters.md) | read |  |
| [Retrieve Letter](actions/retrieve-letter.md) | read |  |

### Postcard

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Postcard](actions/cancel-postcard.md) | delete |  |
| [Create Postcard](actions/create-postcard.md) | create |  |
| [List Postcards](actions/list-postcards.md) | read |  |
| [Retrieve Postcard](actions/retrieve-postcard.md) | read |  |

### Us Autocompletion

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete US Addresses](actions/autocomplete-us-addresses.md) | read |  |

### Us Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Verify US Addresses](actions/bulk-verify-us-addresses.md) | create |  |
| [Verify US Address](actions/verify-us-address.md) | create |  |

### Us Zip Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup US ZIP Code](actions/lookup-uszip-code.md) | read |  |

