---
title: "release notes v0.37.0"
linkTitle: "release notes v0.37.0"
date: 2026-12-22
type: docs
---

# OpenShift Migration Advisor — release notes — `v0.37.0`

Compare: `v0.35.0` → `v0.37.0`

> **Note:** Version v0.36.0 was skipped. This release follows directly from v0.35.0.

## Appliance changes

### Features
- Introduced a rules engine for automated VM classification during discovery, with configurable triggers, built-in default rules, automatic result cleanup on rule changes, and VMware Tools OS matching support
- Added appliance update management with disconnected upload support, connected update notifications with confirmation flow, and automatic cleanup of previous images after upgrades
- Added ability to export detected VMs from the appliance
- Expanded storage and disk inventory data, now showing guest disk usage, controller topology, and storage multipath details
- Enhanced VM network details with vNIC configuration including adapter type, MAC address, and connected status
- Added physical uplink connections, teaming configuration, virtual switch names, and MTU values to the networking inventory
- Added migration recommendations to appliance group reports
- Added column picker for customizing VM table views

### Fixes
- Fixed performance regression in appliance VM operations that significantly slowed discovery and rule processing
- Fixed appliance re-registration after collection deletion not updating console inventory, leaving a stale "Up to date" status
- Fixed VM lists not including tag metadata and improved tag data loading performance
- Fixed inventory details tab showing only the Networking card, with Storage, Infrastructure summary, Cluster, and Host hardware cards missing
- Fixed network attached to Appliance VM not appearing in assessment reports and cluster details
- Fixed missing VM Encryption Policy in inventory views
- Fixed unexpected error message when canceling a Storage Offload Estimator run
- Fixed disk capacity not being correctly converted in the UI
- Removed unnecessary vSphere annotation column from VM tables
- Fixed login modal briefly appearing when navigating back from VM details page
- Fixed unnecessary API call causing 404 errors on the appliance assessment page

## Console changes

### Features
- The redesigned assessment report page is now the default view
- Migrated all endpoints to v2 API and removed deprecated v1 assessment endpoints
- Assessment names are now automatically deduplicated to prevent naming conflicts
- Added storage data to assessment reports

### API changes (not yet available in the UI)
- Added API endpoint to list uploaded RVTools file names for an assessment
- VM network adapter metadata (vNIC type, MAC address, connected status) is now available in the inventory API

### Fixes
- Fixed Red Hat sharing status displaying "Sharing error" with a 400 Bad Request tooltip
- Fixed vCenter report header displaying "0 clusters"
- Fixed viewing groups dropdown not working
- Fixed assessment deletion not refreshing the table and returning invalid response data
- Fixed "Create a new assessment" link in the Limited recommendations alert redirecting to the wrong page
- Fixed cost estimation tool failing with a 404 "assessment not found" error
- Fixed inability to select a cluster in the discovery appliance report page
- Fixed assessment report disabling cluster and vCenter dropdowns despite data being available
- Fixed mixed valid and invalid RVTools files silently creating assessments without warning about excluded files
- Fixed "Create a new assessment" button not working immediately after assessment creation
- Fixed appliance re-registration after collection deletion showing stale "Up to date" status in the console
- Fixed manual assessment updates unexpectedly refreshing the subset inventory
- Fixed assessments table overflowing horizontally at narrower viewports
- Fixed Source column incorrectly showing "Connected discovery appliance" for manually uploaded inventories
- Fixed assessments created from manually uploaded inventory being stored with the wrong type
- Fixed incorrect header and subtitle displayed when opening the Migration timeline tool
- Fixed inconsistent breadcrumbs in Discovery OVA and RVTools reports
- Fixed RVTools upload modal showing 0% progress bars before upload starts

## Offline Analyzer changes

### Features
- Added storage detail to offline analyzer reports, showing disk and multipath information
- Added physical uplink connections, teaming configuration, virtual switch names, and MTU values to the networking inventory
- Added migration recommendations to RVTools group reports
- Added column picker for customizing VM table views

### Fixes
- Fixed inventory details tab showing only the Networking card, with other inventory cards missing
- Removed unnecessary vSphere annotation column from VM tables
- Fixed disk capacity not being correctly converted in the UI
