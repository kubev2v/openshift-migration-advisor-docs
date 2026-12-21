---
title: "Updating the discovery appliance"
linkTitle: "Appliance updates"
description: "Install a new agent image and keep your existing reports."
weight: 4
---

Use the connected steps if your appliance is set up to share data with Red Hat. If sharing is off, use the disconnected steps.

## Before you begin

- Wait for report collection and deep inspection to finish. Reports are temporarily unavailable during the agent restart.
- On the appliance, check the installed version in **Software updates**. If you see **In-place update not available** or the console offers **Generate new OVA file** for an **Outdated** environment, [deploy a replacement appliance]({{< relref "tutorial.md#discovery-agent-flow" >}}).
- Make sure the appliance’s data disk has free space equal to at least three times the size of the update file.

## Update a disconnected appliance

1. On a computer that can reach the Red Hat Hybrid Cloud Console, find your appliance in [Migration Advisor **Environments**](https://console.redhat.com/openshift/migration-assessment/environments/).
2. Select **Update available**, note the new version, and select **Download image**. You can also use **Download agent image** from the actions menu. Keep the `.tar` file (up to 3 GiB) until you’ve verified the update.

   ![Update available in the Agent version column, with the Download image button](download-agent-image.png)

   The download button may be missing for **Uploaded manually** or **Image downloaded**, even if the browser download was interrupted. Continue if you have a complete, compatible file and know its version. If you still need the file, contact Red Hat Support.

3. If you use a different computer to access the appliance, copy the file there. On the appliance, open **Software updates**. Click **Choose file**, select the file, and click **Update appliance**.

   ![Software updates download and upload cards with the Choose file and Update appliance buttons](upload-agent-image.png)

## Update a connected appliance

The appliance needs access to the Red Hat Hybrid Cloud Console to download the update. If you expect an update and **Update appliance** is missing, check again in a few hours.

1. Open **Software updates** from the appliance menu or from the **Update available** banner.
2. Click **Update appliance**, check the version you’re updating to, and click **Update now**. The appliance downloads and installs the image.

   ![Connected update dialog showing the installed and target versions and the Update now button](confirm-update.png)

## During and after the update

Keep the appliance on and the tab open. **Updating appliance** stays on screen while the image transfers, the appliance checks it, and the agent restarts. Slow transfers can take longer than the restart. The page refreshes automatically.

![Updating appliance screen with a progress indicator and an automatic refresh message](updating-appliance.png)

When the update succeeds, you’ll see **Appliance is up to date**. Connected appliances return to **Software updates**. Disconnected appliances return to **Virtual machines overview**. Check that **Software updates** shows the version you expected and that you can open your reports.

### If the update does not complete

- For an upload error, check the available disk space and fix the reported problem before retrying with a complete file. For a connected download error, check that the appliance can reach the console.
- If the update looks stuck, allow time for the transfer and restart. Then open the appliance in a private browser window and check **Software updates**. Contact Red Hat Support if the version is still wrong, the appliance stays unavailable, or your reports are missing.
