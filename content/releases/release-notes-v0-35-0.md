---
title: "release notes v0.35.0"
linkTitle: "release notes v0.35.0"
date: 2026-12-10
type: docs
---

# OpenShift Migration Advisor — release notes — `v0.35.0`

Compare: `v0.34.0` → `v0.35.0`

## Appliance changes

### Features
- Introduced customizable appliance detection rules for identifying specific virtual appliances in the inventory, with the ability to activate, deactivate, and manage built-in rules
- Added migration velocity chart to the recommendations report
- Added VMkernel interface details and virtual switch MTU information to the network inventory
- Increased appliance data disk to 15 GiB for better reliability with large inventories

### API changes (not yet available in the UI)
- Added migration complexity scoring, time estimation, and cluster sizing recommendations to the appliance API
- Connected appliances can now download and stage update images via the agent API

### Fixes
- Fixed UI crash when excluding or including VMs in reports
- Fixed Storage Offload Estimator page requiring a manual refresh to display data
- Fixed missing "Data collected on" and "Last updated" timestamps on report pages and groups table
- Fixed guest network information to correctly include both IPv4 and IPv6 addresses per network interface

## Console changes

### Features
- Added agent image download action in the sources table for downloading the latest appliance image

### Fixes
- Fixed multi-RVTools assessment creation failing when multiple files were selected
- Fixed pressing Enter inside the "Assessment name" input closing the "Create assessment from RVTools" modal without submitting
- Fixed discovery appliance connection instructions to include the required port 3333
- Fixed inconsistent terminology and messaging in the "Delete discovery appliance" confirmation modal
- Fixed assessment inventory saving assessment names instead of original RVTools filenames

## Offline Analyzer changes

### Features
- Removed usage columns from the VMs table for a cleaner interface
- Added VMkernel interface details and virtual switch MTU information to the network inventory

### Fixes
- Fixed virtual machines not being filtered by the selected vCenter
- Fixed sizer returning HTTP 500 instead of 400 for client-side sizing constraint failures
