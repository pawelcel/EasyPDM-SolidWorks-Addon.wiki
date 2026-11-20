# Installation

## 1. Download

From the [latest release](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/releases) download three files:

- `EasyPDM_SolidWorks_Addin_vX.Y.Z.zip`: the add-in, `install.cmd`, `uninstall.cmd`
- `EasyPDMUpload.swp` and `EasyPDMDownload.swp`: the EasyPDM macros, which the add-in runs

## 2. Unpack into a folder that stays

Unpack the zip into a folder you will not move or delete, for example `C:\EasyPDM\SolidWorks`.
SOLIDWORKS loads the add-in from there. Put both `.swp` files **into the same folder**.

```
C:\EasyPDM\SolidWorks\
    EasyPDM.SolidWorks.Addin.dll
    EasyPDMUpload.swp
    EasyPDMDownload.swp
    install.cmd
    uninstall.cmd
    ...
```

## 3. Register the add-in

Close SOLIDWORKS. Right-click `install.cmd` → **Run as administrator**. It clears the
"downloaded from the internet" mark from the files (without that, Windows does not let
SOLIDWORKS load the DLL) and registers the add-in. It ends with *EasyPDM add-in registered*;
*Registration failed* means it was not run as administrator.

## 4. Start SOLIDWORKS

Open a part, an assembly or a drawing: the **EasyPDM** tab is in the CommandManager, and the
EasyPDM document panel is a tab of the Task Pane on the right.

![The EasyPDM tab in the CommandManager](images/ribbon.png)

The add-in loads at start-up for the Windows user who installed it. Other users of the same
computer tick **EasyPDM** under **Tools → Add-Ins** (both columns: active now and at start-up).
If the tab does not appear, check that list first.

Then [sign in](Signing-in).

## Updating

Close SOLIDWORKS, unpack the new release into **the same folder** over the old files (the
`.swp` files too), and run `install.cmd` as administrator again. If the EasyPDM tab still
shows the old buttons, right-click it, remove it, and restart SOLIDWORKS: the add-in creates
it anew.

## Removing

Run `uninstall.cmd` as administrator, then delete the folder.

## Without the add-in

The two macros work on their own too: **Tools → Macro → Run**, or on toolbar buttons of your
own (Tools → Customize → Commands → Macro). Which procedure goes on which button:
[the README](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon#an-easypdm-toolbar). The
document panel, Lock and the outdated-component check come only with the add-in.

## When something does not work

Three logs in `%TEMP%` (paste `%TEMP%` into the Explorer address bar):

| File | Written by |
|---|---|
| `EasyPDM_addin.log` | the add-in: what it asked the server and decided |
| `EasyPDM_macro.log` | the Upload macro |
| `EasyPDM_download_macro.log` | the Download macro |
