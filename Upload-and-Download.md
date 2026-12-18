# Upload and Download

## Upload

Open the part, assembly or drawing you want to send and click **Upload**.

- **A document already in EasyPDM** is sent to its item without opening the browser: SOLIDWORKS
  asks whether to export a STEP (the 3D preview in EasyPDM) and a PDF.
- **A new document** opens EasyPDM in the browser, where you choose: **New item** (project,
  type, name and properties), **Duplicate** an existing one, or **Attach to existing**. The
  upload goes on by itself once you confirm there.
- **An assembly** is sent with its components: a summary lists them first, components new to
  EasyPDM get a form in the browser one after another, and the BOM follows the assembly's tree.
  Components *In progress* are updated too; *Under review* and *Released* ones are never sent.
- A **released** item gets a new revision only after you confirm it and add a comment; an item
  **under review** cannot be uploaded until the review is over.

The document is saved under EasyPDM's name, `record (name).REVISION.SLDPRT`; a file it was
saved under before stays on disk untouched. The upload's progress shows in EasyPDM's
transfer panel in the browser.

### When Upload refuses

Before it sends anything, Upload checks the document and its components against EasyPDM. When
one of them is **older than its file in EasyPDM**, because someone has meanwhile uploaded a new
revision or the same revision again, Upload stops and lists them, with who uploaded the newer
file and when. Sending would overwrite their work with an assembly built on the old file.

Click **Download**, fetch the newest files, and upload again. The [document panel](Document-panel#components-of-an-assembly)
marks the same components with ⚠ before you even click.

## The folder

Downloaded files, and the copies Upload saves under their EasyPDM names, go to one folder. Pick
it once with **Folder** on the EasyPDM tab; Upload and Download then use it without asking. They
ask only while no folder is set — the first run, or a macro used without the add-in — and the
answer is kept as the folder from then on. A whole drive (`D:\`) is fine.

![The EasyPDM tab with the Folder button, in SOLIDWORKS](images/solidworks-folder.png)

## Download

Click **Download**. EasyPDM opens in the browser with a search: pick the item. SOLIDWORKS then
fetches the file, for an assembly together with **all of its components**, into
[the folder](#the-folder), and opens it. Only the file's own name is used, so a file can never
land outside that folder.

- A file already there under the same name and size is not downloaded again.
- When you have an older revision of an item and EasyPDM has a newer one, Download asks
  whether to fetch it.
