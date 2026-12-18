# EasyPDM for SolidWorks

An **EasyPDM add-in** for SOLIDWORKS: send the document you work on to an
[EasyPDM](https://github.com/pawelcel/EasyPDM) server, fetch parts and assemblies from it,
lock the item you are changing, and see at a glance which item you have open and whether the
components of your assembly are the newest files.

![The EasyPDM tab in SOLIDWORKS: Upload, Download, Folder, Lock, Report and Log in/out](images/ribbon.png)

Everything EasyPDM adds sits in three places:

| Where | What is there |
|---|---|
| **EasyPDM tab** (CommandManager, for parts, assemblies and drawings) | Upload, Download, Folder, Lock, Report, Log in/out |
| **Tools → EasyPDM** menu | the same commands, and Panel |
| **EasyPDM document panel** (a tab of the Task Pane, on the right) | the active document's item, its buttons, and for an assembly the state of every component |

![A part with the EasyPDM document panel in the Task Pane](images/panel-part.png)

## Pages

1. [Installation](Installation): download, unpack, run `install.cmd`, start SOLIDWORKS
2. [Signing in](Signing-in): approve SOLIDWORKS in the browser, once
3. [Document panel](Document-panel): the item, the lock, outdated components
4. [Upload and Download](Upload-and-Download): sending and fetching, and when Upload refuses
5. [Drawing sheets](Drawing-sheets): the EasyPDM sheet formats and the title block filled in from EasyPDM

Tested on SOLIDWORKS 2024 SP5 on Windows. Needs an EasyPDM 0.9 server or later for signing in
through the browser and the outdated-component check.

## Language

The add-in and the macros speak SOLIDWORKS' language: English, Polish or German. With **Use
English language menus** ticked (Tools → Options → System Options → General) they are in
English, whatever language Windows is in. They pick the language when SOLIDWORKS starts.

![Tools → Options → General: Use English language menus](images/options-english-menus.png)
