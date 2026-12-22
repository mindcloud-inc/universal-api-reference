# <img src="https://images.mindcloud.co/apps/icons/pilvio_1776777358905.png" alt="Pilvio logo" width="28" height="28"> Pilvio: Universal API

Cloud infrastructure provider for managing virtual machines, storage, networking, billing resources, and account configuration through the Pilvio REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pilvio/latest
- **Category:** IT Operations / DevOps
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pilvio.com/
- **Vendor API docs:** https://api.pilvio.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Get S3 Keys](actions/get-s3-keys.md) | read |  |
| [List SSH Keys](actions/list-ssh-keys.md) | read |  |
| [List Tokens](actions/list-tokens.md) | read |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Get VM Info](actions/get-vm-info.md) | read |  |
| [List VMs](actions/list-vms.md) | read |  |

### Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Floating IP](actions/get-floating-ip.md) | read |  |
| [Get Load Balancer](actions/get-load-balancer.md) | read |  |
| [List Floating IPs](actions/list-floating-ips.md) | read |  |
| [List Load Balancers](actions/list-load-balancers.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Disk](actions/get-disk.md) | read |  |
| [Get S3 API Info](actions/get-s3-api-info.md) | read |  |
| [List Disks](actions/list-disks.md) | read |  |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bucket](actions/get-bucket.md) | read |  |
| [List Buckets](actions/list-buckets.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Account Details](actions/get-billing-account-details.md) | read |  |
| [List Billing Accounts](actions/list-billing-accounts.md) | read |  |

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [List Firewalls](actions/list-firewalls.md) | read |  |

### Resource Allocations

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Account Resources](actions/list-billing-account-resources.md) | read |  |
| [List VM Resource Pools](actions/list-vm-resource-pools.md) | read |  |

### Sync States

| Action | Operation | Description |
| --- | --- | --- |
| [List Replicas](actions/list-replicas.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Network Data](actions/get-network-data.md) | read |  |
| [Get VM Parameters](actions/get-vm-parameters.md) | read |  |
| [List App Catalog Images](actions/list-app-catalog-images.md) | read |  |
| [List Bootable Media Images](actions/list-bootable-media-images.md) | read |  |
| [List Networks](actions/list-networks.md) | read |  |
| [List Plain OS Images](actions/list-plain-os-images.md) | read |  |
| [List VM Images](actions/list-vm-images.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get S3 User](actions/get-s3-user.md) | read |  |
| [Get User Info](actions/get-user-info.md) | read |  |

