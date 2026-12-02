---
title: "release notes v0.34.0"
linkTitle: "release notes v0.34.0"
date: 2026-12-02
type: docs
---

# OpenShift Migration Advisor — release notes — `v0.34.0`

Compare: `v0.33.1` → `v0.34.0`

## Appliance changes

### Features
- Added a Guest OS column to the Virtual Machines table with filtering and sorting by guest OS
- vSphere tags and VM annotations are now shown in the Virtual Machines overview and available as filters
- The Virtual Machines overview and group reports now show when data was collected

### API changes (not yet available in the UI)
- New endpoint to upload an appliance update image in disconnected mode and check the update result
- VM details and the disks export now include RDM disk backing details: device name, compatibility mode, backing UUID, and the matched host LUN
- Datastore inventory and exports now include storage array identity (UUID, name, vendor, model)
- New appliance detection mechanism that evaluates rules per VM and emits evidence with a confidence level, plus an API for managing detection rules

### Fixes
- Agent version reporting no longer shows unknown for the agent Git commit on pipeline-built appliance images

## Console changes

### Features
- Assessment tables and reports now show Data collected on and Imported to console timestamps, replacing Last updated
- Added a comparison table of assessment methods to the assessments empty state

### API changes (not yet available in the UI)
- Assessment enhancement data now includes port mirroring details
- Connected appliances can download the appliance image and update themselves in place via a presigned URL, with a new endpoint reporting image upgrade availability
- Sources now report the appliance version actually running, with update-availability checks and minimum-version gating for in-place updates
- RDM disk backing details and storage array identity are now ingested and exposed through the planner inventory API

### Fixes
- Saving manual environment details with out-of-range values now shows clear field-specific validation messages instead of a raw API error
- The Export Report button no longer stays disabled after a successful RVTools upload
- Partner users can now see assessments shared from discovery appliances, and all assessments are grouped in a single assessments page

## Offline Analyzer changes

### Features
- Added a Guest OS column to the Virtual Machines table with filtering and sorting by guest OS
- vSphere tags and VM annotations are now shown in the Virtual Machines overview and available as filters
- Additional RVTools files can now be uploaded and appended to an existing collection directly from the report page

### API changes (not yet available in the UI)
- VM details and the disks export now include RDM disk backing details: device name, compatibility mode, backing UUID, and the matched host LUN
- Datastore inventory and exports now include storage array identity (UUID, name, vendor, model)
- New endpoint that estimates cluster architecture requirements (workers and control plane) from the collected inventory

### Fixes
- Increased the maximum number of RVTools files that can be uploaded at once to 50
