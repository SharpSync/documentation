---
description: >-
  Submitting a BOM in SharpSync writes its values back into the CAD files it
  was sent from
icon: file-pen
---

# Write Back To CAD

`Send BOM` brings a BOM from your CAD software into SharpSync. Write-back goes the other way: when you click `Submit` on that BOM, SharpSync writes its values into the custom properties of the CAD files and saves them.

For example, an engineer sends an assembly from SOLIDWORKS. In SharpSync, the ERP fills in each part's description. The engineer clicks `Submit`, the browser asks to open the **SharpSync Protocol Handler**, and SOLIDWORKS opens each file, writes the new description into its `Description` property, and saves it.

Write-back works with the SOLIDWORKS add-in, version 3.3.0 or later. Other CAD add-ins don't have it yet.

* [What must be in place](write-back-to-cad.md#what-must-be-in-place)
* [Install the SharpSync Protocol Handler](write-back-to-cad.md#install-the-sharpsync-protocol-handler)
* [Switch it on in SOLIDWORKS](write-back-to-cad.md#switch-it-on-in-solidworks)
* [What is written](write-back-to-cad.md#what-is-written)
* [What happens when you click Submit](write-back-to-cad.md#what-happens-when-you-click-submit)
* [If nothing opens](write-back-to-cad.md#if-nothing-opens)
* [Files that aren't updated](write-back-to-cad.md#files-that-arent-updated)
* [Messages](write-back-to-cad.md#messages)

### What must be in place

All three of these, or nothing is written into your files:

1. **Write-back is switched on for your organization.** CADSharp switches it on: ask us through the [support desk](../fundamentals/getting-started/support.md).
2. **The SharpSync Protocol Handler is installed on the PC,** with the SOLIDWORKS add-in 3.3.0 or later (below).
3. **Each Windows user switches it on** in the add-in's `Settings`. It starts off.

Only BOMs sent with the SOLIDWORKS add-in 3.3.0 or later are written back. A BOM sent with an earlier version, or a CSV file uploaded in SharpSync, is submitted as before, with nothing written back.

### Install the SharpSync Protocol Handler

* Download the **SharpSync Protocol Handler Client** from the `Downloads` section in `SharpSync`. Its name ends with its version (for example `1.0.0`)
* Run it. Windows asks for permission to make changes, showing **CADSharp LLC** as the verified publisher. The installer installs the handler for every user of the PC, in `C:\Program Files\CADSharp LLC\SharpSync Protocol Handler`, and ends on a `Completed` page
* Install the [SharpSync SOLIDWORKS add-in](../data-sources/solidworks.md#prerequisites) 3.3.0 or later, if it isn't already. Its installer adds its part of write-back by itself
* The handler needs Windows with .NET Framework 4.8, which current versions of Windows 10 and 11 include

To remove it, open `Settings` > `Apps` > `Installed apps` in Windows, find **SharpSync Protocol Handler** and click `Uninstall`. `Submit` then writes nothing back, and the add-ins work as before.

### Switch it on in SOLIDWORKS

In SOLIDWORKS, open `Tools` > `SharpSync` > `Settings`. Under `Write back to SOLIDWORKS`, tick **When a BOM is submitted in SharpSync, write its values back into my SOLIDWORKS files**.

Each Windows user ticks it once on each PC. It starts unticked, so nothing is written into a user's files until they tick it.

If the handler isn't installed on the PC, `Settings` shows this instead of the box:

```
Install the SharpSync Protocol Handler to write submitted BOM values back into your SOLIDWORKS files.
```

### What is written

* Only the [property mappings](../fundamentals/property-mappings/property-mapping-settings.md#update-data-source-on-submit) that have `Update Source On Submit` ticked for the Primary Data Source. Other mappings are never written
* The value is the one SharpSync exports for the row, after your export rules
* A value is written only when it differs from the file's. A file with nothing to change is left as it is and not saved
* Each value goes where `Send BOM` reads it: the configuration's property if the file has one, otherwise the file's `Custom` property. A property the file doesn't have yet is added to the configuration the BOM used

### What happens when you click Submit

1. SharpSync shows a blue note for a few seconds:

   ```
   Writing this BOM's values back into your CAD files. If nothing opened, the SharpSync Protocol Handler isn't installed on this PC: see Write Back To CAD in the SharpSync docs, or ask your administrator.
   ```
2. Your browser asks to open **SharpSync Protocol Handler**. Click `Open`. The browser can remember the answer for app.sharpsync.net if you tick its "Always allow" box.
3. A small SharpSync window lists the steps. If SOLIDWORKS isn't running, it starts SOLIDWORKS. If a SOLIDWORKS dialog is open, it waits and says `SolidWorks is busy. Close any open SolidWorks dialog to continue`. With more than one SOLIDWORKS open, it uses the one that has the most of the BOM's files open.
4. SOLIDWORKS opens each file, writes its values and saves it.
5. When it's done: if you had the BOM's top file open, SOLIDWORKS and its files stay open. Otherwise the files write-back opened are closed, and if write-back started SOLIDWORKS, SOLIDWORKS closes too.
6. The BOM's card in SharpSync shows the result: `Completed`, or `Completed with errors` if a file wasn't updated.

Write-back runs on the PC where you click `Submit`, and opens each file where it was when the BOM was sent. Submit from the PC that sent the BOM, or from one where the files have the same paths.

If submitting to your ERP fails, the BOM's values are still written back into your files. The blue note then stays until you close it, beside the red message about the ERP.

### If nothing opens

* **The blue note shows, but nothing opens:** the SharpSync Protocol Handler isn't installed on this PC. [Install it](write-back-to-cad.md#install-the-sharpsync-protocol-handler), then send the BOM again from SOLIDWORKS and submit the new one.
* **No blue note shows:** this BOM isn't written back. Either write-back isn't switched on for your organization (see [What must be in place](write-back-to-cad.md#what-must-be-in-place)), or the BOM wasn't sent with the SOLIDWORKS add-in 3.3.0 or later, for example a CSV file uploaded in SharpSync.

### Files that aren't updated

The SharpSync window lists each file that wasn't updated, with the reason. `Copy` copies the list. The BOM's other files are written as usual.

| The window says                                                                                                      | What to do                                                       |
| -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `bracket.sldprt was not updated: it has unsaved changes. Save or close it, then submit again.`                        | Save or close the file in SOLIDWORKS                             |
| `bracket.sldprt was not updated: it is read-only, or checked in to PDM. Check it out or make it writable, then submit again.` | Check the file out, or clear its read-only attribute             |
| `bracket.sldprt was not updated: it was not found at C:\Parts\bracket.sldprt.`                                       | The file moved, or this PC keeps it elsewhere. Submit from the PC that sent the BOM |
| `bracket.sldprt was not updated: SolidWorks could not open it.`                                                       | Open the file in SOLIDWORKS to see why                           |

Writing can be cancelled from the add-in's progress window. The files written before you cancelled keep their new values, and the window says how many rows were done.

A submitted BOM can't be changed. To write it back again, send the BOM again from SOLIDWORKS and submit the new one.

### Messages

If the PC can't write the BOM back, the handler shows a message and writes nothing. The BOM's card shows `Completed with warnings`.

```
This BOM was sent from SOLIDWORKS, but SOLIDWORKS write-back is switched off on this PC. You can switch it on in the add-in's Settings.
```

[Switch it on](write-back-to-cad.md#switch-it-on-in-solidworks), then send and submit the BOM again.

```
This BOM was sent from SOLIDWORKS, but SOLIDWORKS write-back isn't installed on this PC, so nothing was written back.
```

Install the SOLIDWORKS add-in 3.3.0 or later on this PC, switch it on, then send and submit the BOM again.
