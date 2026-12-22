# <img src="https://images.mindcloud.co/apps/icons/giftbit-icon-filled-256_1774470962763.png" alt="Giftbit logo" width="28" height="28"> Giftbit: Universal API

Send and manage digital rewards, gift cards, and payouts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/giftbit/latest
- **Category:** Commerce
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.giftbit.com
- **Vendor API docs:** https://www.giftbit.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping](actions/ping.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftbit/actions/ping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [List Brands](actions/list-brands.md) | read | Lists available reward brands in Giftbit. |
| [Retrieve Brand](actions/retrieve-brand.md) | read | Retrieves a reward brand from Giftbit. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign Order](actions/create-campaign-order.md) | create | Creates a Giftbit campaign order for emailed or shortlink rewards. |
| [Retrieve Order by ID](actions/retrieve-order-by-id.md) | read | Retrieves a Giftbit order by ID. |

### Direct Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Direct Link Order](actions/create-direct-link-order.md) | create | Creates a direct link reward order in Giftbit. |

### Funds

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Funding Information](actions/retrieve-funding-information.md) | read | Retrieves your Giftbit account balance details. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link URLs](actions/get-link-urls.md) | read | Retrieves generated reward links for a Giftbit order. |

### Ping

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read | Tests your Giftbit authentication and API health. |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [List Regions](actions/list-regions.md) | read | Lists reward regions available in Giftbit. |

### Reward

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Reward](actions/cancel-reward.md) | delete | Cancels an unclaimed reward in Giftbit. |
| [Create Embedded Reward](actions/create-embedded-reward.md) | create | Creates an embedded Giftbit reward for immediate in-app delivery. |
| [List Rewards](actions/list-rewards.md) | read | Lists rewards in your Giftbit account. |
| [Resend Reward](actions/resend-reward.md) | update | Resends a reward to its recipient in Giftbit. |
| [Retrieve Reward](actions/retrieve-reward.md) | read | Retrieves a reward by UUID from Giftbit. |

