# Document panel

The EasyPDM document panel is a tab of SOLIDWORKS' **Task Pane** (on the right; the blue "E"
icon). **Panel** on the EasyPDM tab opens it. It follows the document you have active.

![A part with the EasyPDM document panel](images/panel-part.png)

For the active document it shows:

| Field | |
|---|---|
| **Record** | the item's record name in EasyPDM |
| **Name** | the item's name |
| **Revision** | its current revision |
| **Status** | In progress, Under review, Released or Cancelled |
| **Locked by** | who holds the lock, or nobody |

and the buttons **Refresh**, **Open in browser** (the item itself in EasyPDM), **Lock for
editing** / **Release lock**, **Upload** and **Log in** / **Log out**.

A document is recognised by the link the Upload macro writes into its custom properties
(`EasyPDM_ItemId`). A document that has never been uploaded shows *This document is not in
EasyPDM yet*.

## The lock

One button locks and releases:

- **Lock for editing** when nobody holds the lock: after it only you can change the item.
- **Release lock** when you hold it. On the EasyPDM tab, **Lock** is then shown pressed.
- Greyed out for a **released or cancelled** item, which cannot be changed, and while
  **someone else** holds the lock; the tooltip says why.

## Components of an assembly

For an assembly the panel lists the document and every component it is built from (for a part
it shows only a line, and only when the part is outdated), as in the FeatureManager tree; the same component used several
times shows once with its quantity (×2). Each row starts with its state:

| | State |
|---|---|
| ✓ | **newest**: the same file as in EasyPDM |
| ⚠ | **newer file in EasyPDM**: someone uploaded a new revision or the same revision again; the tooltip says who and when |
| • | **changed here, not uploaded** |
| – | **not in EasyPDM yet**, **no file in EasyPDM**, or **not loaded** (a lightweight component) |

and the revision you have here and the one in EasyPDM, plus 🔒 and a name when someone holds
that component's lock.

![The document panel for an assembly](images/panel-assembly-closeup.png)

When any row has ⚠, Upload refuses: see [Upload and Download](Upload-and-Download#when-upload-refuses).

A file is recognised by the version stamp the Upload macro writes into it
(`EasyPDM_ContentVersion` custom property), which stays when SOLIDWORKS saves the file again
unchanged; files uploaded by older macros are recognised by their content.

## Report a problem

**Report**, here and on the EasyPDM tab, opens the document's item in the browser with EasyPDM's report
form on it: say what is wrong and add a photo or a file. What happens next is in
[Report a problem](https://github.com/pawelcel/EasyPDM/wiki/Using-EasyPDM#report-a-problem) on the
EasyPDM wiki. Needs EasyPDM 26.12.18.
