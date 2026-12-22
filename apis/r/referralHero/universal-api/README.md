# <img src="https://images.mindcloud.co/apps/icons/referral-hero_1774450067842.png" alt="ReferralHero logo" width="28" height="28"> ReferralHero: Universal API

Manage referral campaigns, subscribers, rewards, and coupons

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/referralHero/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://referralhero.com/
- **Vendor API docs:** https://support.referralhero.com/integrate/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralHero/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupons](actions/create-coupons.md) | create | Creates coupons in ReferralHero. |
| [List Coupons](actions/list-coupons.md) | read | Retrieves coupons from a coupon group in ReferralHero. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon Group](actions/create-coupon-group.md) | create | Creates a coupon group in ReferralHero. |
| [List Coupon Groups](actions/list-coupon-groups.md) | read | Retrieves coupon groups from ReferralHero. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in ReferralHero. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from ReferralHero. |

### Reward

| Action | Operation | Description |
| --- | --- | --- |
| [List List Rewards](actions/list-list-rewards.md) | read | Retrieves rewards for a list in ReferralHero. |
| [List Rewards for All Subscribers](actions/list-rewards-for-all-subscribers.md) | read | Retrieves all subscriber rewards for a list in ReferralHero. |
| [List Subscriber Rewards](actions/list-subscriber-rewards.md) | read | Retrieves rewards unlocked by a subscriber in ReferralHero. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber](actions/add-subscriber.md) | create | Creates a new subscriber in ReferralHero. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes an existing subscriber from ReferralHero. |
| [Get List Leaderboard](actions/get-list-leaderboard.md) | read | Retrieves a list leaderboard from ReferralHero. |
| [List All Level 2 Referrals](actions/list-all-level2-referrals.md) | read | Retrieves all level 2 referrals from ReferralHero. |
| [List Level 1 Referrals](actions/list-level1-referrals.md) | read | Retrieves level 1 referrals from ReferralHero. |
| [List Level 2 Referrals](actions/list-level2-referrals.md) | read | Retrieves level 2 referrals from ReferralHero. |
| [List Level 3 Referrals](actions/list-level3-referrals.md) | read | Retrieves level 3 referrals from ReferralHero. |
| [List Referred Subscribers](actions/list-referred-subscribers.md) | read | Retrieves referred subscribers from ReferralHero. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from a list in ReferralHero. |
| [Retrieve Subscriber by Email](actions/retrieve-subscriber-by-email.md) | read | Retrieves a subscriber from ReferralHero by email address. |
| [Retrieve Subscriber by ID](actions/retrieve-subscriber-by-id.md) | read | Retrieves a subscriber from ReferralHero by ID. |
| [Retrieve Subscriber by MWR](actions/retrieve-subscriber-by-mwr.md) | read | Finds a subscriber in ReferralHero by MWR. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in ReferralHero. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Track Bulk Transactions](actions/track-bulk-transactions.md) | create | Creates bulk subscriber transactions in ReferralHero. |
| [Track Single Transaction](actions/track-single-transaction.md) | create | Creates a transaction for a subscriber in ReferralHero. |

