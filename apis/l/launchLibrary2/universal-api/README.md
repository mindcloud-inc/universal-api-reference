# <img src="https://images.mindcloud.co/apps/icons/ll2-logo_1777486633281.png" alt="Launch Library 2 logo" width="28" height="28"> Launch Library 2: Universal API

Public REST API from The Space Devs for rocket launches, space events, agencies, astronauts, spacecraft, pads, programs, and related spaceflight data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/launchLibrary2/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://thespacedevs.com/llapi
- **Vendor API docs:** https://ll.thespacedevs.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Agency](actions/get-agency.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/get-agency/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "121"
  }
}'
```

## Actions (24)

### Agency

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agency](actions/get-agency.md) | read |  |
| [List Agencies](actions/list-agencies.md) | read |  |

### Astronaut

| Action | Operation | Description |
| --- | --- | --- |
| [Get Astronaut](actions/get-astronaut.md) | read |  |
| [List Astronauts](actions/list-astronauts.md) | read |  |

### Docking Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Docking Events](actions/list-docking-events.md) | read |  |

### Expedition

| Action | Operation | Description |
| --- | --- | --- |
| [List Expeditions](actions/list-expeditions.md) | read |  |

### Launch

| Action | Operation | Description |
| --- | --- | --- |
| [Get Launch](actions/get-launch.md) | read |  |
| [List Launches](actions/list-launches.md) | read |  |
| [List Previous Launches](actions/list-previous-launches.md) | read |  |
| [List Upcoming Launches](actions/list-upcoming-launches.md) | read |  |

### Launch Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read |  |

### Launch Pad

| Action | Operation | Description |
| --- | --- | --- |
| [List Pads](actions/list-pads.md) | read |  |

### Launcher Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [List Launcher Configurations](actions/list-launcher-configurations.md) | read |  |

### Payload

| Action | Operation | Description |
| --- | --- | --- |
| [List Payloads](actions/list-payloads.md) | read |  |

### Space Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read |  |
| [List Events](actions/list-events.md) | read |  |
| [List Previous Events](actions/list-previous-events.md) | read |  |
| [List Upcoming Events](actions/list-upcoming-events.md) | read |  |

### Space Program

| Action | Operation | Description |
| --- | --- | --- |
| [List Programs](actions/list-programs.md) | read |  |

### Space Station

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space Station](actions/get-space-station.md) | read |  |
| [List Space Stations](actions/list-space-stations.md) | read |  |

### Spacecraft

| Action | Operation | Description |
| --- | --- | --- |
| [List Spacecraft](actions/list-spacecraft.md) | read |  |

### Spacewalk

| Action | Operation | Description |
| --- | --- | --- |
| [List Spacewalks](actions/list-spacewalks.md) | read |  |

### Update

| Action | Operation | Description |
| --- | --- | --- |
| [List Updates](actions/list-updates.md) | read |  |

