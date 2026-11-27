# UV fluorescence batch workflow v0.17

The workflow is designed for separately arranged leaves on a dark background. It starts with a three-row, two-column grid per leaf. Change the grid for the whole batch, or add and remove individual circles in Review.

## Start on Windows

1. Extract the ZIP. Open Anaconda Prompt or Miniforge Prompt and change to the extracted archive folder (the folder containing `launcher.py` and `requirements.txt`). Create the environment with `conda create -n uv-quantification python=3.11 pip`, activate it with `conda activate uv-quantification`, and install the listed packages with `python -m pip install -r requirements.txt`. Then run `python launcher.py` or `Start.cmd` from that folder.
2. Choose **Start a new review**, then **Add folder**. Select one or more camera folders or a common parent folder. The workflow pairs files such as …_Fl-Marker.jpg and …_Fl_UV.tif by acquisition name and image dimensions.
3. Check the circles in the browser and approve each image. Click **Download approval**.
4. In the launcher, click **Export measurements**, then select the review folder and the downloaded JSON file. The launcher opens the results folder after the export.

For earlier batches, **Open an existing review** creates an updated review page next to the original. Select **Batch → Import approval or saved progress** to restore positions, genotypes, plant IDs and previously active double circles from the same batch. Both older Freigabe.json files and new Approval.json files can be loaded.

## Choose the circle type

- Click **Add circle** under **Review**, then click the desired centre in the white-light image. The new circle is assigned to the detected leaf at that position. If the click falls outside a detected outline, the selected leaf is used. Enter the genotype individually for each extra circle.
- To delete a measurement circle, select it and click **Remove selected**. Open **Removed circles** to restore it if needed. Removed circles are listed in the QC table and omitted from the measurements. Each leaf keeps its movable background reference.
- To remove several circles in the current image, click **Select multiple**, click the circles in the white-light image and click **Remove selected**. Click a selected circle again to deselect it.
- For an uninfiltrated leaf, choose it under **Review → Leaf and plant ID**, then click **Exclude leaf**. This hides all of its circles and skips its background, UV and ilastik measurements. Select the leaf again and click **Restore leaf** to undo it. You can also remove the background directly once that leaf has no active measurement circles.
- **Single circle** uses the entire measurement area.
- **Double circle** adds a centred inner ring. Drag both rings together so the inner ring covers the puncture. The measured area excludes the part of the inner circle inside the outer circle.
- Under **Batch**, click **Use double circles for all sites** to convert every active single circle in the batch. Background circles, excluded sites and absent sites are skipped. Existing double circles retain their size and position. Reapprove images with converted circles.
- To make an exception, select the individual site in **Review** and click **Single circle**.
- Under **Pixel sizes**, set the batch measurement radius (50–120 px, default 50) and the inner radius for new double circles (5–35 px, default 12). The inner radius of an existing double circle can be edited separately. Background circles use a 50 px radius.

Use the linked 2× and 4× zoom to check placement. Arrow keys on the white-light image move the selected site by one original pixel, or ten with Shift. The geometry warnings flag potential overlap and estimated leaf-edge contacts. **Suggest background** uses leaf geometry to find an area away from measurement circles. Check the proposed site for undamaged tissue.

## Genotypes and plant IDs

Under **Batch → Batch genotype template**, use **+ Row** or **+ Column** to insert an axis. Use the **×** in a single cell, row header or column header to hide its circles across the batch. Use **+** in a disabled cell to restore that position and its genotype. **Undo grid change** restores the previous grid during the current session. Existing circles retain their positions. Check new circle proposals in the images and reapprove the batch.

The genotype template under **Batch** applies to the corresponding template sites. Under **Review → Genotype, notes and exclusion**, choose a label from the batch suggestions or type your own. The export uses the template spelling for equivalent labels. A missing “P-” in “Loop” is corrected when that construct and its exact variant match the batch template. Distinct variants stay separate.

Under **Batch → Plant IDs across images**, select the leaves from one plant, enter its optional ID (for example P01), then click **Apply ID to selected leaves**. **Show** displays the corresponding leaf on the image. Six leaves can share an ID, including when they are spread across images. Each image lists its detected leaves. For a single-leaf edit, use **Review → Leaf and plant ID**. Reapprove the images whose IDs changed and download the updated approval.

**Save progress** creates a file for continuing the review. Use the finished approval for measurement. If the browser blocks the approval download, copy the text under **Approval text for the Windows launcher** and cancel the launcher's file dialog to paste it.

## UV and ilastik

UV measurements use the original 16-bit TIFF pixel values. The workflow checks the alignment between white light and UV and accounts for small translations. The output includes mean, median, Q90 and background-corrected values.

To include ilastik results, add the mask folder before generating suggestions. Use an existing Simple Segmentation file such as …_Fl_v2_2.tiff on the same pixel grid. Classes are 1 background, 2 healthy tissue, 3 cell death and 4 artifact. Cell death area is 100 × class 3 / (class 2 + class 3).

## Results

New batches use `ROI_Review`, `Review.html` and `Suggestions.json`. Exports go to `Results`. Earlier review folders and approvals are supported. Filenames, headers, warnings and chart labels are in English. Source paths, genotype labels and notes are carried through as entered.

- `ROI_Intensity.csv` and `ilastik_Areas.csv` retain full-circle values for comparison. Columns ending in `_excluding_puncture` use the selected geometry. For a single circle, these match the full circle. For a double circle, they omit the inner area. The `circle_type` column records the circle type.
- `ROI_QC.csv` records coordinates, geometry warnings and exclusions. `Leaf_Assignments.csv` records optional plant IDs. `Background.csv` and `Image_Metadata.csv` describe the background measurements and image provenance.
- `Group_Statistics.csv` summarises the grouped plots. Files starting with `Bar_` are generated as PNG, PDF and editable SVG when genotype labels are available. Bars show means and error bars show one standard deviation across leaf values. The plots are descriptive.
- Keep the review folder and approval file to reproduce the run. `Run.json` records the selected radius, measurement mode and file checksums.

## Command line

The archive provides `requirements.txt`, which lists Python 3.11 and the required Python packages. Conda provides the environment; pip installs the packages from that requirements file. Run the commands from Anaconda Prompt or Miniforge Prompt.

    python workflow.py suggest "C:\Path\Images" "C:\Path\ROI_Review" --additional-folder "D:\Other\ImageFolder"
    python workflow.py review "C:\Path\ROI_Review" "C:\Path\ROI_Review\Review_v0_17.html"
    python workflow.py measure "C:\Path\ROI_Review" "C:\Path\Approval.json" "C:\Path\Results"



