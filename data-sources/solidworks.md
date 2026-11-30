---
icon: uncharted
---

# SolidWorks

### Bill of Material (BOM) level features

<table><thead><tr><th width="335.0078125">Feature</th><th width="115.390625" align="center">Read</th><th width="144.890625" align="center">Create</th><th width="113.16796875" align="center">Update</th></tr></thead><tbody><tr><td>BOM hierarchy</td><td align="center"><span data-gb-custom-inline data-tag="emoji" data-code="2705">✅</span></td><td align="center">N/A</td><td align="center">N/A</td></tr><tr><td>BOM meta data **</td><td align="center"><span data-gb-custom-inline data-tag="emoji" data-code="2705">✅</span></td><td align="center">N/A</td><td align="center"><span data-gb-custom-inline data-tag="emoji" data-code="2705">✅</span>**</td></tr><tr><td>BOM quantities</td><td align="center"><span data-gb-custom-inline data-tag="emoji" data-code="2705">✅</span></td><td align="center">N/A</td><td align="center">N/A</td></tr><tr><td>Component thumbnails</td><td align="center"><span data-gb-custom-inline data-tag="emoji" data-code="2705">✅</span></td><td align="center">N/A</td><td align="center">N/A</td></tr><tr><td>BOM Configurations</td><td align="center"><span data-gb-custom-inline data-tag="emoji" data-code="2705">✅</span></td><td align="center">N/A</td><td align="center">N/A</td></tr><tr><td>File derivative transfers (e.g. STEP, DXF)</td><td align="center"><span data-gb-custom-inline data-tag="emoji" data-code="2705">✅</span></td><td align="center">N/A</td><td align="center">N/A</td></tr><tr><td></td><td align="center"></td><td align="center"></td><td align="center"></td></tr></tbody></table>

\*\* When a BOM is submitted, its values can be written back into your SOLIDWORKS files. CADSharp switches this on for your organization on request: see [Write back to CAD](../advanced/write-back-to-cad.md)

## SolidWorks Add-in Setup

SolidWorks files (\*.sldasm, \*.sldprt) are utilized to import Bills of Materials (BOMs) from desktop-based CAD software into SharpSync. (Drawing files' BOM's are not currently supported, but if demand is high enough we will consider it) Follow the steps below to begin importing data into SharpSync using CSV files.

* [Prerequisites](solidworks.md#prerequisites)
* [Turn the add-in on in SOLIDWORKS](solidworks.md#turn-the-add-in-on-in-solidworks)
* [Setup Instructions](solidworks.md#setup-instructions)
* [Send a Bill of Materials to SharpSync](solidworks.md#send-a-bill-of-materials-to-sharpsync)
* [What the BOM includes](solidworks.md#what-the-bom-includes)
* [When the BOM is not sent](solidworks.md#when-the-bom-is-not-sent)
* [Write values back to your files](../advanced/write-back-to-cad.md)

### Prerequisites

* An installation of SOLIDWORKS 2024 or later
* Download the **SharpSync SOLIDWORKS Client** from the `Downloads` section in `SharpSync`. Its name ends with the add-in's version (for example `3.3.0`). Close SOLIDWORKS and run the installer. Windows asks for permission to make changes, showing **CADSharp LLC** as the verified publisher. The installer installs the add-in for every user of the PC, in `C:\Program Files\CADSharp LLC\SharpSync SOLIDWORKS Add-in`, and replaces any earlier version of this add-in
* Versions 3.1.1 and earlier could be installed for one Windows account only (`Just me`), which was their default. The new installer can't replace such an install, and stops with "SharpSync SOLIDWORKS Integration is installed for your Windows account only (Just me), so this installer can't replace it." If you see it, open `Settings` > `Apps` > `Installed apps` in Windows, find **SharpSync SOLIDWORKS Integration**, click `Uninstall`, then run the new installer again
* An assembly or part file
* Drawings Bill of Materials are not supported yet, but talk to us about integration

### Turn the add-in on in SOLIDWORKS

The installer turns the add-in on for the Windows user who ran it, so SOLIDWORKS loads it every time it starts. Open a part or assembly: the **SharpSync** tab is on the ribbon.

If another Windows user of the same PC starts SOLIDWORKS, **SharpSync** is listed in `Tools` > `Add-Ins` but not ticked. That user ticks both its boxes once: the one before the name loads it now, and the one under `Start Up` loads it every time SOLIDWORKS starts.

### Setup Instructions

#### Setup the CSV datasource in SharpSync

* From the [`Data sources` ](../fundamentals/data-sources.md#core-concept-sources) section, add the CSV Data Source as the Primary Data Source
* Click the `Configure` button > `BOM Configuration`
* On a new line each, enter the Custom Properties to read
* These properties should be the standard properties that exist in any given SolidWorks file. If it does not exist, a blank value will be used
* Properties are read from the `Configuration` tab first, then the `Custom` tab. A property that exists on the `Configuration` tab is used even when it's empty
* Each value entered here will be available as an `Accessor` (Property) in the `Property Mappings` tab
* Make sure to add the Quantity / Qty / qty. column (this will be used later in the property mappings). (The exact naming is not important, as long as it reflects the quantity of parts in an assembly)

> For example if you want to display custom properties `Number`, `Description`, `Material`, then enter these on a new line each

* Click the `Save` button
* On the main Data Source tab, make sure that the `Primary Component Identifier` matches with your `Number` custom property.

The primary component identifier is the identifier that is unique across data source domains. If this is `Number` or `No` or `PartNumber` then the assumption is this property exists in both SolidWorks and your ERP solution.

{% hint style="success" %}
&#x20;It does not have to be called `Number`. It can be called anything as long as it exists as a SolidWorks custom property. A file with no value in this property stops the BOM from being sent: see [When the BOM is not sent](solidworks.md#when-the-bom-is-not-sent)
{% endhint %}

In the example below I've setup

* Number
* Description
* Revision
* Qty (Settings > Is Quantity property must be enabled)

#### Configure the Add-in

After installing the SOLIDWORKS add-in, log in and check which identifier it will use. Make sure your SOLIDWORKS files have the required properties. (Flattened BOMs are not supported)

The **SharpSync** tab has `Login`, `Logout` and `Send BOM`. The `Tools` > `SharpSync` menu has these and two more, `Settings` and `About`.

* `Login`: the SharpSync login page opens in a window. Log in the same way as on the SharpSync website. If successful, the window will close
* `Logout`: logs you out of the add-in
* `Settings`: shows the `Primary Component Identifier` of your CSV Data Source. You can't change it here: change it in the Data Source. `VIEW LOGS` opens the folder that holds the add-in's log files
  * From 3.3.0, `Settings` also has the `Write back to SOLIDWORKS` box, which starts unticked. Tick it to have SharpSync write a submitted BOM's values back into your files: see [Write back to CAD](../advanced/write-back-to-cad.md#switch-it-on-in-solidworks)
  * If you're not logged in, the login window opens first. If you close it without logging in, the add-in says "Settings were not opened as you are not logged in to SharpSync, please log in and try again."
* `About`: shows the add-in's version, whether you're logged in or not. Its `SETTINGS` button opens `Settings`
* `Send BOM`: sends the open file's BOM (see below)

The SharpSync icons follow SOLIDWORKS's light or dark background (`Tools` > `Options` > `System Options` > `Colors`, the `Background` setting). If you change it, restart SOLIDWORKS to update them.

### Send a Bill of Materials to SharpSync

To send a Bill of Materials (BOM) to SharpSync:

* Open a part or assembly file
* Click the `Send BOM` button on the **SharpSync** tab
* If you're not logged in, or your login has expired, the SharpSync login window opens first. Log in, and the BOM is sent
* While the BOM is being sent, SOLIDWORKS's status bar says `Sending the BOM to SharpSync...`. Clicking `Send BOM` again during that time does nothing, so the BOM is sent once
* SharpSync's BOMs list opens in your browser, with the BOM you sent expanded
* The active configuration of the assembly is used to display data in SharpSync

<figure><img src="../.gitbook/assets/swx_send_bom.png" alt=""><figcaption><p>The SharpSync tab: click Send BOM to send the Bill of Materials to SharpSync</p></figcaption></figure>

* The configuration for the assembly is loaded in SharpSync.
* The version will always be shown as `current`.
* If you want to use information from different versions, the add-in for `SolidWorks PDM Professional` is recommended.

<figure><img src="../.gitbook/assets/swx_new_bom_visible.png" alt=""><figcaption></figcaption></figure>



In the example below, the hierarchy in SharpSync is displayed using the mapped `Number` property mapped in SharpSync.

Notice that the component names are taken from the `Number` primary component identifier

<figure><img src="../.gitbook/assets/swx_hierarchy_displayed.png" alt=""><figcaption></figcaption></figure>



You're now ready to submit this to your ERP. When you submit it, SharpSync can also write its values back into your SOLIDWORKS files: see [Write back to CAD](../advanced/write-back-to-cad.md).

### What the BOM includes

The BOM follows your SOLIDWORKS settings, so it has the same rows as an indented SOLIDWORKS BOM of the open assembly. Each component is read in the configuration its parent assembly uses.

| In SOLIDWORKS                                    | In SharpSync                                                                                                                     |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| Suppressed component                             | Left out, with everything under it                                                                                               |
| Component excluded from the BOM                  | Left out, with everything under it                                                                                               |
| Envelope component                               | Left out, with everything under it                                                                                               |
| Sub-assembly with child display set to `Show`    | A row, with its children under it                                                                                                |
| Sub-assembly with child display set to `Hide`    | A row, without its children                                                                                                      |
| Sub-assembly with child display set to `Promote` | No row. Its children move up one level and their quantities multiply: a sub-assembly used twice that holds 4 bolts gives 8 bolts |

Child display is in the sub-assembly's configuration properties, under `Bill of Materials Options` > `Child component display when used as subassembly`. It only applies to a sub-assembly: the assembly you open and send always gets a row with its children.

#### Lightweight assemblies

You can send the BOM of an assembly opened in Lightweight mode. The add-in first resolves any lightweight components, without asking, because it can't read them otherwise. On a large assembly, sending takes longer while the parts load. The components stay resolved afterwards.

The BOM of an assembly opened in `Large Design Review` can't be sent. The add-in stops with `Could not read the components of...` and nothing is saved. Open the assembly in Resolved or Lightweight mode and send it again.

### When the BOM is not sent

If there's a problem, the add-in shows one `BOM not sent` dialog that lists it, and nothing is saved. Fix the problem, then click the `Send BOM` button again.

**You closed the login window without logging in:**

```
The BOM was not sent as you are not logged in to SharpSync, please log in and try again.
```

Click `Send BOM` again, and log in when the window opens.

The add-in checks your files first. A list stops at 25 lines, followed by "…and N more". Fix those and send the BOM again to see the rest.

**A file has no identifier.** Each file is named with its configuration:

```
These files have no 'Number' value, so the BOM was not sent:
bracket.sldprt (Default)
```

Give each file a value. If a listed file already has one, its configuration has its own empty `Number` property, which is used before the file's. Fill it in or delete it.

**Two files or configurations share an identifier under one parent:**

```
BOLT-5 is used by 2 different files under TOP-100: bolt.sldprt, bolt-copy.sldprt
BOLT-5 is used by 2 configurations of bolt.sldprt under TOP-100: M6x20, M6x30
```

An identifier names one file in one configuration, so give each one its own identifier, or use one file. The same file in the same configuration used several times is fine: it's one row with its count.

**A component can't be read:**

```
Could not read the components of TOP-100.SLDASM. Make sure the assembly is fully loaded, then try again
Could not resolve bolt-1 (C:\Parts\bolt.sldprt), which is loaded lightweight. Set it to resolved in SOLIDWORKS, then try again
Could not read bolt-1 (C:\Parts\bolt.sldprt). Make sure the file can be opened and the assembly is fully loaded, then try again
```

The add-in stops here rather than send a BOM with rows missing. Do what the message says, then send the BOM again.

Once these pass, SharpSync checks the BOM's structure. [BOM not saved](../fundamentals/troubleshooting/bom-not-saved.md) explains each of its messages and how to fix it.
