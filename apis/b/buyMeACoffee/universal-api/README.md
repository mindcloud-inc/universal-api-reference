# <img src="https://images.mindcloud.co/apps/icons/buy-me-acoffee_1773710469516.png" alt="Buy Me a Coffee logo" width="28" height="28"> Buy Me a Coffee: Universal API

Read your Buy Me a Coffee memberships, supporters, and extras purchases using a personal access token.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/buyMeACoffee/latest
- **Category:** Commerce
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://buymeacoffee.com
- **Vendor API docs:** https://developers.buymeacoffee.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Onetime Supporters](actions/list-onetime-supporters.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buyMeACoffee/actions/list-onetime-supporters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Extras Purchases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extra Purchase](actions/get-extra-purchase.md) | read | Retrieves an extra purchase from Buy Me a Coffee by purchase ID. |
| [List Extra Purchases](actions/list-extra-purchases.md) | read | Retrieves extra purchases from Buy Me a Coffee. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member](actions/get-member.md) | read | Retrieves a member from Buy Me a Coffee by membership ID. |
| [List Members](actions/list-members.md) | read | Retrieves members from Buy Me a Coffee. |

### Supporters

| Action | Operation | Description |
| --- | --- | --- |
| [Get Onetime Supporter](actions/get-onetime-supporter.md) | read | Retrieves one-time supporter details from Buy Me a Coffee by supporter ID. |
| [List Onetime Supporters](actions/list-onetime-supporters.md) | read | Retrieves onetime supporters from Buy Me a Coffee. |

