---
icon: arrow-down-to-bracket
---

# Downloading and installing the add-in

SolidWorks PDM is a data management solution from Dassault Systémes. It allows you to manage SolidWorks files and their revisions, along with metadata like Vendor, Material, Description, etc.

### Prerequisites

* PDM Professional 2024 or later must be used. The add-in is built for PDM 2024 and also runs on every later version
* The PDM Professional version API must be exposed to the internet using the Web API setup guide
* We do support bi-directional sync on request, but this is disabled by default to prevent updates to already approved data

### Downloading the add-in

The download for the PDM client may be found at [https://app.sharpsync.net/admin/downloads](https://app.sharpsync.net/admin/downloads)

{% hint style="info" %}
The PDM Client is only available for Windows machines. It is not available for Mac or Linux.
{% endhint %}

* Login on SharpSync
* Navigate to the Downloads section
* Download the **SharpSync SOLIDWORKS PDM Client**. Its name ends with the add-in's version (for example `2.0.2`), and the same download is for every PDM version from 2024 on

<figure><img src="../../.gitbook/assets/Screenshot 2026-10-28 at 10.01.26 AM.png" alt=""><figcaption></figcaption></figure>



### Installing the add-in

{% hint style="info" %}
By default Windows will block all `.dll` and `.exe` files downloaded from an internet source. Because of this the add-in will fail to install. You first need to unblock it.
{% endhint %}

#### Unblocking the zip file

Unblock the zip file before you extract it. Windows then extracts every file in it unblocked, so you don't have to unblock them one by one.

* Right click the downloaded zip file > `Properties`
* At the bottom of the first tab, there is a security warning
* Select the checkbox reading `Unblock`
* Click the apply button

<figure><img src="../../.gitbook/assets/swpdm_client_unblock_files.png" alt=""><figcaption><p>The Unblock checkbox, shown here on one of the add-in's files</p></figcaption></figure>

Failing to do so may result in the following message when installing a PDM add-in:

> "The archive server could not open the Windows Registry",

#### Extracting the files

Extract the files to a convenient location (e.g. Desktop) using `Right click > Extract all...`.

If you extracted the files before unblocking the zip file, delete the extracted folder, unblock the zip file, and extract it again.

#### Adding the add-in to the vault

* Open the administration tool and login on the vault
* Right click Add-ins > New Add-in

<figure><img src="../../.gitbook/assets/swpdm_client_addin_add.png" alt=""><figcaption></figcaption></figure>

* Open the extracted `SharpSync SOLIDWORKS PDM Client` folder. Select all its files except these four, which you leave out for now:
  * `Microsoft.Web.WebView2.Core.dll`
  * `Microsoft.Web.WebView2.WinForms.dll`
  * `Microsoft.Web.WebView2.Wpf.dll`
  * `Newtonsoft.Json.dll`
* Click Open
* _You have chosen to load a .Net add-in_ appears. This is expected: click OK
* The add-in's summary shows **SharpSync PDM Addin** and its version. PDM shows the version as a whole number: version 2.0.2 shows as `302000002`. Click OK
* Double-click the add-in, open its Files tab and click Add Files. Add the three `Microsoft.Web.WebView2` files, and click OK

<figure><img src="../../.gitbook/assets/image (61).png" alt=""><figcaption><p>The add-in's Files tab, with its Add Files button</p></figcaption></figure>

Don't add `Newtonsoft.Json.dll`. PDM refuses it, and the add-in works without it.

{% hint style="info" %}
If _An older version of the add-in is already loaded in memory_ appears when you click Open, one of the four files above was selected. Click OK, and add the add-in again without them.
{% endhint %}

#### If you see no other error messages, the add-in is considered installed

Here are some other steps in case installation still fails.

There are several things that can cause this error but these are the fixes that resolved this issue 100% of the time:

* Right click each `*.dll`file, go to Properties, and check 'Unblock' in the lower right hand corner. This works most of the time (example above).
* If that doesn't work, or your company's policy doesn't let you unblock files (the `Unblock` checkbox is missing), install the add-in from an Admin Export (`*.cex`) file instead: export the add-in as a `*.cex` from a system where it installed, or ask SharpSync support for one, and import it on the end user's system. Bear in mind that this may cause other issues though, so only use it as a last resort.
* It can also happen when the .net framework that the add-in is written against does not exist on the machine where the -is being installed

### Updating the add-in

To update the add-in, remove it from the vault and add the new version. Your settings are kept, because they're stored in the vault, not in the add-in.

{% hint style="warning" %}
To PDM, version 2.0.2 is a different add-in from the versions before it. Remove the old SharpSync add-in from **every** vault that has it before you add 2.0.2. A vault that has both loads both, and the SharpSync menu shows every item twice.
{% endhint %}

* Download the new version of the add-in from SharpSync, then unblock and extract it as described above
* Open the administration tool. In each vault that has the SharpSync add-in, right click the add-in under Add-ins > Remove, then click Yes. Versions up to 202601041 are listed as `sharpsync-addin-swxpdm`, and versions from 2.0.2 as `sharpsync-addin-swpdm`
* Close the administration tool. Open Task Manager (`Ctrl+Shift+Esc`) and check that no **SOLIDWORKS PDM Administration** is left under Processes
* Open the administration tool again, and add the new version as described in [Adding the add-in to the vault](#adding-the-add-in-to-the-vault)
* Check that Add-ins lists one SharpSync add-in, with the new version (`302000002` for 2.0.2)
* Right click the add-in > Configure SharpSync. If you're asked to log in, click Connect... and log in. Check your settings, then click Save. The add-in sends BOMs with the settings saved in the vault, and saving makes them match what the window shows

{% hint style="info" %}
Any client machines will need to be restarted before they can use the newer version of the add-in.
{% endhint %}

#### Delete the old log files

If the add-in you're updating is older than version **202601041**, delete its log files once after updating. Older versions wrote the add-in's settings to its log every time they were saved in **Configure SharpSync**, including the SQL password and SharpSync sign-in tokens. Version 202601041 and later don't, but they keep writing to the same files, so the old entries stay until you delete them.

On each computer that has the add-in, for each Windows user who uses it:

* Restart the computer (the update needs this anyway), and do the next steps before you open the vault in File Explorer
* Press `Windows + R`, enter `%LOCALAPPDATA%\CADSharp LLC\SharpSync PDM Addin` and click **OK**
* Delete `log-debug.log` and `log-error.log`. The add-in creates new ones the next time it runs

{% hint style="warning" %}
If you've sent these log files to anyone, including SharpSync support, change the password of every SQL account entered on the **SQL Configuration** tab of Configure SharpSync, including the setup account, and enter the new password there.
{% endhint %}
