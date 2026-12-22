# <img src="https://images.mindcloud.co/apps/icons/encircle_1773839659950.png" alt="Encircle logo" width="28" height="28"> Encircle: Universal API

Document claims, inspections, equipment, and restoration field data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/encircle/latest
- **Category:** Support / Field Service
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.getencircle.com
- **Vendor API docs:** https://encircleinc.github.io/public-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Find Claim Assignments](actions/find-claim-assignments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encircle/actions/find-claim-assignments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "propertyClaimId": 1
  }
}'
```

## Actions (24)

### Equipment

| Action | Operation | Description |
| --- | --- | --- |
| [Find Equipment](actions/find-equipment.md) | read | Retrieves equipment from Encircle. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Find Claim Media](actions/find-claim-media.md) | read | Retrieves claim media from Encircle. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Claim Note](actions/create-claim-note.md) | create | Creates a claim note in Encircle. |
| [Find Claim Notes](actions/find-claim-notes.md) | read | Retrieves claim notes from Encircle. |
| [Get Claim Note](actions/get-claim-note.md) | read | Retrieves a claim note from Encircle by ID. |
| [Update Claim Note](actions/update-claim-note.md) | update | Updates a claim note in Encircle. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Find Organizations](actions/find-organizations.md) | read | Retrieves organizations from Encircle. |

### Organization Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Find Organization Brands](actions/find-organization-brands.md) | read | Retrieves organization brands from Encircle. |

### Property Claim

| Action | Operation | Description |
| --- | --- | --- |
| [Create Property Claim](actions/create-property-claim.md) | create | Creates a property claim in Encircle. |
| [Find Property Claims](actions/find-property-claims.md) | read | Retrieves property claims from Encircle. |
| [Get Property Claim](actions/get-property-claim.md) | read | Retrieves a property claim from Encircle by ID. |
| [Update Property Claim](actions/update-property-claim.md) | update | Updates a property claim in Encircle. |

### Property Inspection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Property Inspection](actions/create-property-inspection.md) | create | Creates a property inspection in Encircle. |
| [Find Property Inspections](actions/find-property-inspections.md) | read | Retrieves property inspections from Encircle. |
| [Get Property Inspection](actions/get-property-inspection.md) | read | Retrieves a property inspection from Encircle by ID. |
| [Update Property Inspection](actions/update-property-inspection.md) | update | Updates a property inspection in Encircle. |

### Room

| Action | Operation | Description |
| --- | --- | --- |
| [Find Claim Rooms](actions/find-claim-rooms.md) | read | Retrieves claim rooms from Encircle. |
| [Find Inspection Rooms](actions/find-inspection-rooms.md) | read | Retrieves inspection rooms from Encircle. |

### Structure

| Action | Operation | Description |
| --- | --- | --- |
| [Find Claim Structures](actions/find-claim-structures.md) | read | Retrieves claim structures from Encircle. |
| [Find Inspection Structures](actions/find-inspection-structures.md) | read | Retrieves inspection structures from Encircle. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Assign User To Claim](actions/assign-user-to-claim.md) | create | Assigns a user to a property claim in Encircle. |
| [Find Claim Assignments](actions/find-claim-assignments.md) | read | Retrieves claim assignments from Encircle. |
| [Find Inspection Assignments](actions/find-inspection-assignments.md) | read | Retrieves inspection assignments from Encircle. |
| [Unassign User From Claim](actions/unassign-user-from-claim.md) | delete | Unassigns a user from a property claim in Encircle. |

