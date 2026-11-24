# Drawing sheets

EasyPDM has its own drawing sheet for SOLIDWORKS, A3, A2 and A1 landscape: a frame, grid
references and a title block filled in from EasyPDM, the same as in FreeCAD.

![An A3 drawing on the EasyPDM sheet in SOLIDWORKS](images/solidworks-sheet-a3.png)

## Setting it up, once

1. Download the sheet formats (`.slddrt`) and drawing templates (`.drwdot`) of the sizes you use
   from [`templates/`](https://github.com/pawelcel/EasyPDM-SolidWorks-Addon/tree/main/templates).
2. Put them in one folder and add it under **Tools → Options → System Options → File
   Locations**, both to **Sheet Formats** and to **Document Templates**.
3. Start new drawings from `EasyPDM_A3_Landscape.drwdot` (or A2, A1).

## Filled in by Upload

When you **upload a drawing** on the EasyPDM sheet, Upload fills the title block in from
EasyPDM before it saves the drawing and exports its PDF: the name with its translations, the
drawing number, revision, material, mass, company and logo, a **processes table** above the
title block and a **revision table** in the top-right corner. Uploading again replaces them
(the features *EasyPDM processes*, *EasyPDM revisions* and *EasyPDM logo* in the
FeatureManager tree; do not rename them).

![The title block filled in from EasyPDM](images/solidworks-sheet-title-block.png)

## Parts list and balloons on assembly drawings

On the first sheet of an **assembly's** drawing, Upload also builds a **parts list** above the
processes table: number, drawing number, manufacturer / standard, order number and quantity
of each direct component. The number is the component's position in the assembly's structure
in EasyPDM, and every **balloon** on the drawing gets the number of the component it points
at. Change the order in EasyPDM and upload the drawing again: the list and the balloons
follow. A list too long for the space above the processes table continues in a column to
its left. Needs EasyPDM 0.9.4 or later.

![An assembly drawing: the parts list above the title block, balloons numbered from it](images/drawing-parts-list.png)

The balloons stay SOLIDWORKS balloons with their place, leader and look; only their text is
set (as **Balloon text: Text** in their properties). A balloon on something that is not on
the list keeps its text. The list is the feature *EasyPDM parts list*; do not rename it.

**Drawn by** and **approved by** are written into the PDF in EasyPDM when the item is sent for
review and released; the `.SLDDRW` keeps them empty.

Uploading a part or an assembly never exports a PDF: the item's PDF is its drawing.
