# <img src="https://images.mindcloud.co/apps/icons/coast_1782918415997.png" alt="Coast logo" width="28" height="28"> Coast: Universal API

Use the Coast API to manage account settings, cards, departments, locations, people, policies, roles, purchases, and vehicles within a Coast account.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/coast/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 42
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://coastpay.com
- **Vendor API docs:** https://coastpay.com/integrations/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Account](actions/getmyaccount.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coast/actions/getmyaccount/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (42)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Account](actions/getmyaccount.md) | read |  |

### Account Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Update My Account Settings](actions/updatemyaccountsettings.md) | update |  |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card By ID](actions/getcard.md) | read |  |
| [Get All Cards](actions/getcards.md) | read |  |
| [Update Everyday Purchase Card By ID](actions/updateeverydaypurchasecardbyid.md) | update |  |
| [Update Fleet Card By ID](actions/updatefleetcardbyid.md) | update |  |
| [Update Personalized Card By ID](actions/updatepersonalizedcardbyid.md) | update |  |
| [Update Project Card By ID](actions/updateprojectcardbyid.md) | update |  |
| [Update Subscription Card By ID](actions/updatesubscriptioncardbyid.md) | update |  |
| [Update Vehicle PIN Card By ID](actions/updatevehiclepincardbyid.md) | update |  |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [Create Department](actions/createdepartment.md) | create |  |
| [Delete Department By ID](actions/deletedepartment.md) | delete |  |
| [Get Department By ID](actions/getdepartment.md) | read |  |
| [Get All Departments](actions/getdepartments.md) | read |  |
| [Update Department By ID](actions/updatedepartment.md) | update |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/createlocation.md) | create |  |
| [Delete Location By ID](actions/deletelocation.md) | delete |  |
| [Get Location By ID](actions/getlocation.md) | read |  |
| [Get All Locations](actions/getlocations.md) | read |  |
| [Update Location By ID](actions/updatelocation.md) | update |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/createperson.md) | create |  |
| [Get All People](actions/getpeople.md) | read |  |
| [Get Person By ID](actions/getperson.md) | read |  |
| [Update Person By ID](actions/updateperson.md) | update |  |

### Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Create Policy](actions/createpolicy.md) | create |  |
| [Get All Policies](actions/getpolicies.md) | read |  |
| [Get Policy By ID](actions/getpolicy.md) | read |  |
| [Update Policy By ID](actions/updatepolicy.md) | update |  |

### Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase By ID](actions/getpurchase.md) | read |  |
| [Get All Purchases](actions/getpurchases.md) | read |  |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/createrole.md) | create |  |
| [Get Role By ID](actions/getrole.md) | read |  |
| [Get All Roles](actions/getroles.md) | read |  |
| [Update Role By ID](actions/updaterole.md) | update |  |

### Telematic

| Action | Operation | Description |
| --- | --- | --- |
| [Update Vehicle Stats](actions/updatevehiclestats.md) | create |  |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vehicle](actions/createvehicle.md) | create |  |
| [Get Vehicle By ID](actions/getvehicle.md) | read |  |
| [Get All Vehicles](actions/getvehicles.md) | read |  |
| [Update Vehicle By ID](actions/updatevehicle.md) | update |  |

### Virtual Card

| Action | Operation | Description |
| --- | --- | --- |
| [Order Everyday Purchase Virtual Card](actions/ordereverydaypurchasevirtualcard.md) | create |  |
| [Order Project Virtual Card](actions/orderprojectvirtualcard.md) | create |  |
| [Order Subscription Virtual Card](actions/ordersubscriptionvirtualcard.md) | create |  |

