---
title: "Updating the discovery appliance"
linkTitle: "Appliance updates"
description: "Install an agent image on an existing OpenShift Migration Advisor appliance."
weight: 4
---

Update the agent image in place to keep using the same OpenShift Migration Advisor discovery appliance and its collected reports. Use the connected procedure if the appliance is configured to share data with Red Hat. If sharing is disabled, use the disconnected procedure to download the image from the console and upload it to the appliance.

The screenshots show example versions.

## Before you begin

- Open the existing appliance and check the installed version on **Software updates**.
- Wait for any report collection or deep inspection to finish. Schedule the update for a time when you can pause access to the appliance and its reports.
- Make sure the appliance has enough free space on its data disk. Staging requires free space of at least three times the update archive size.
- Check that the installed version supports an in-place update to the offered version. If the appliance shows **In-place update not available** or the console offers **Generate new OVA file** for an **Outdated** environment, generate a new OVA and [deploy a replacement appliance]({{< relref "tutorial.md#discovery-agent-flow" >}}).

## Update a disconnected appliance

Use a workstation that can access the Red Hat Hybrid Cloud Console to download the update. Make the downloaded file available to the browser you use to access the appliance.

1. In [OpenShift Migration Advisor](https://console.redhat.com/openshift/migration-assessment/environments/), open **Environments** and find the environment for your appliance.

   If the row shows **Uploaded manually** or **Image downloaded**, the download actions may be unavailable. **Image downloaded** can appear even if the browser download was interrupted. If you have a complete, compatible archive and know its target version, continue with the upload on the appliance. If you still need the archive and the download action is unavailable, contact Red Hat Support for update guidance.

2. In the **Agent version** column, select **Update available** and record the offered version. Click **Download image** to get the agent image archive (`.tar`, up to 3 GiB). The environment's actions menu also offers **Download agent image**. Keep the archive until you verify the installed version on the appliance, since the console can hide the download action after serving the file.

   ![Update available in the Agent version column, with the Download image button](download-agent-image.png)

3. On the existing appliance, open **Software updates** from the left navigation. Under **Upload the image to update**, click **Choose file** and select the downloaded archive.
4. Click **Update appliance** to start the upload and installation.

   ![Software updates download and upload cards with the Choose file and Update appliance buttons](upload-agent-image.png)

## Update a connected appliance

The appliance must be connected to the Red Hat Hybrid Cloud Console to retrieve the update.

1. On the appliance, open **Software updates** from the left navigation or select **Update appliance** in the **Update available** banner on **Virtual machines overview**.
2. On **Software updates**, select **Update appliance**. Check the installed and target versions in the confirmation dialog, then select **Update now**. The appliance downloads the image and starts the installation.

   ![Connected update dialog showing the installed and target versions and the Update now button](confirm-update.png)

## During and after the update

The **Updating appliance** screen covers the image transfer, validation, and agent restart. The transfer can take longer than the restart, depending on the image size and connection speed. Access to reports is temporarily unavailable while the agent service restarts. Keep the appliance powered on and leave the browser tab open. The page refreshes automatically when the update completes.

![Updating appliance screen with a progress indicator and an automatic refresh message](updating-appliance.png)

The appliance shows an **Appliance is up to date** notification on success. The connected flow returns to **Software updates**, and the disconnected flow returns to **Virtual machines overview**. Verify that the installed version on **Software updates** matches the target version and that you can open your existing reports. For a disconnected appliance, the console's **Image downloaded** status tracks the download. Check the appliance itself to verify installation.

### If the update does not complete

- If **Software updates** shows an upload error, check the available disk space and correct the reported problem before retrying with an intact archive. If you need a replacement archive and the console no longer offers the download, contact Red Hat Support.
- If **Software updates** shows a download error on a connected appliance, verify that it can reach the console before retrying.
- If **Updating appliance** stays on screen after you have allowed time for the transfer, validation, and restart, open the appliance URL in a private browser window and check the installed version on **Software updates**. Contact Red Hat Support if the installed version still differs from the target, the appliance remains unavailable, or your reports are missing.
