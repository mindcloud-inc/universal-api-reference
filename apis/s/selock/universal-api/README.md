# <img src="https://images.mindcloud.co/apps/icons/favicon-selock-co-48x48_1776701025865.png" alt="Selock logo" width="28" height="28"> Selock: Universal API

Selock is a smart-lock and guest self check-in platform for hospitality operations. This app wraps the documented Selock data, order, lock-status, and webhook subscription endpoints using the tenant token contract published in Selock's official docs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/selock/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://selock.co/
- **Vendor API docs:** https://selock.co/en/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Token](actions/verify-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selock/actions/verify-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Battery Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe Battery Alert](actions/subscribe-battery.md) | create |  |
| [Unsubscribe Battery Alert](actions/unsubscribe-battery.md) | delete |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read |  |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Token](actions/verify-token.md) | read |  |

### Guest

| Action | Operation | Description |
| --- | --- | --- |
| [List Guests](actions/list-guests.md) | read |  |

### Lock

| Action | Operation | Description |
| --- | --- | --- |
| [Change Lock Status](actions/change-lock-status.md) | update |  |
| [List Locks](actions/list-locks.md) | read |  |

### Lock Close Events

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe Lock Close Events](actions/subscribe-locks-close.md) | create |  |
| [Unsubscribe Lock Close Events](actions/unsubscribe-locks-close.md) | delete |  |

### Lock Events

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe Lock Events](actions/subscribe-locks.md) | create |  |
| [Unsubscribe Lock Events](actions/unsubscribe-locks.md) | delete |  |

### Lock Open Events

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe Lock Open Events](actions/subscribe-locks-open.md) | create |  |
| [Unsubscribe Lock Open Events](actions/unsubscribe-locks-open.md) | delete |  |

### New Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe New Orders](actions/subscribe-orders.md) | create |  |
| [Unsubscribe New Orders](actions/unsubscribe-orders.md) | delete |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read |  |

### Order Changes

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe Order Changes](actions/subscribe-orders-change.md) | create |  |
| [Unsubscribe Order Changes](actions/unsubscribe-orders-change.md) | delete |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Change Order](actions/change-order.md) | update |  |
| [Create Order](actions/create-order.md) | create |  |

### Room

| Action | Operation | Description |
| --- | --- | --- |
| [List Rooms](actions/list-rooms.md) | read |  |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses](actions/list-statuses.md) | read |  |

