# <img src="https://images.mindcloud.co/apps/icons/reward-sciences_1775039654547.png" alt="Reward Sciences logo" width="28" height="28"> Reward Sciences: Universal API

Reward Sciences helps teams run loyalty and rewards programs through a REST API for activities, users, rewards, redemptions, and bids.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rewardSciences/latest
- **Category:** Marketing
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developers.rewardsciences.com
- **Vendor API docs:** https://developers.rewardsciences.com/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Reward Categories](actions/list-reward-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rewardSciences/actions/list-reward-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (10)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Track Activity](actions/track-activity.md) | create |  |

### Reward

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reward](actions/get-reward.md) | read |  |
| [List Rewards](actions/list-rewards.md) | read |  |

### Reward Bid

| Action | Operation | Description |
| --- | --- | --- |
| [Bid On Reward](actions/bid-on-reward.md) | create |  |

### Reward Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Reward Categories](actions/list-reward-categories.md) | read |  |

### Reward Redemption

| Action | Operation | Description |
| --- | --- | --- |
| [Redeem Reward](actions/redeem-reward.md) | create |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User By External Identity](actions/create-user-by-external-identity.md) | create |  |
| [Get User](actions/get-user.md) | read |  |
| [Get User By External Identity](actions/get-user-by-external-identity.md) | read |  |

### User Identity

| Action | Operation | Description |
| --- | --- | --- |
| [Assign External Identity To User](actions/assign-external-identity-to-user.md) | create |  |

