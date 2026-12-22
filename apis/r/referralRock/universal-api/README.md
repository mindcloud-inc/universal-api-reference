# <img src="https://images.mindcloud.co/apps/icons/referral-rock_1774029053739.png" alt="Referral Rock logo" width="28" height="28"> Referral Rock: Universal API

Manage referral programs, members, referrals, rewards, and payouts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/referralRock/latest
- **Category:** Marketing
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://referralrock.com
- **Vendor API docs:** https://api.referralrock.com/help

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Programs](actions/list-programs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-programs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member](actions/create-member.md) | create | Creates a new member in Referral Rock. |
| [Delete Members](actions/delete-members.md) | delete | Deletes existing members from Referral Rock. |
| [List Members](actions/list-members.md) | read | Retrieves referral program members from Referral Rock. |
| [Update Members](actions/update-members.md) | update | Updates existing members in Referral Rock. |

### Member Access Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member Access URLs](actions/create-member-access-urls.md) | create | Creates member share and portal URLs in Referral Rock. |

### Member Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member Statistics](actions/get-member-statistics.md) | read | Retrieves member sharing and reward statistics from Referral Rock. |

### Payouts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payout Transactions](actions/create-payout-transactions.md) | create | Creates payout transactions for pending Referral Rock rewards. |
| [List Payout Transactions](actions/list-payout-transactions.md) | read | Retrieves payout transactions from Referral Rock. |
| [List Payouts](actions/list-payouts.md) | read | Retrieves payout records from Referral Rock. |
| [List Pending Payouts](actions/list-pending-payouts.md) | read | Retrieves pending payouts from Referral Rock. |

### Programs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Program](actions/get-program.md) | read | Retrieves a referral program from Referral Rock by name. |
| [List Programs](actions/list-programs.md) | read | Retrieves referral programs from Referral Rock. |

### Referral

| Action | Operation | Description |
| --- | --- | --- |
| [Create Referral](actions/create-referral.md) | create | Creates a new referral in Referral Rock from a member referral code. |
| [Delete Referrals](actions/delete-referrals.md) | delete | Deletes existing referrals from Referral Rock. |
| [Get Referral](actions/get-referral.md) | read | Retrieves a referral from Referral Rock by email, referral ID, or external ID. |
| [List Referrals](actions/list-referrals.md) | read | Retrieves referral records from Referral Rock. |
| [Update Referrals](actions/update-referrals.md) | update | Updates existing referrals in Referral Rock. |

### Reward

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rewards](actions/create-rewards.md) | create | Creates new rewards in Referral Rock. |
| [Delete Rewards](actions/delete-rewards.md) | delete | Deletes existing rewards from Referral Rock. |
| [Issue Reward](actions/issue-reward.md) | update | Issues a specific reward in Referral Rock. |
| [List Rewards](actions/list-rewards.md) | read | Retrieves reward records from Referral Rock. |
| [Update Rewards](actions/update-rewards.md) | update | Updates existing rewards in Referral Rock. |

### Reward Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Reward Rules](actions/list-reward-rules.md) | read | Retrieves member reward rules from Referral Rock. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Hook](actions/create-hook.md) | create | Creates a webhook subscription in Referral Rock. |
| [Delete Hook](actions/delete-hook.md) | delete | Deletes a webhook subscription from Referral Rock. |

