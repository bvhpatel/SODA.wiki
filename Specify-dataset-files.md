## Background

All SPARC datasets must follow the SPARC Dataset Structure. You can accomplish that in SODA by adding files and folders in the table under the corresponding SPARC folder. This table will then be used by SODA to create your dataset when you reach the "Generate dataset" feature.

## How to 

1. Specify the files/folders that you want to include in each SPARC folder by dragging and dropping them on the desired row or simply use the file/folder browsing buttons. Checkout the tooptip located in each row to learn what files are expected to be added in each of the SPARC folders. The paths of the files/folders you decide to include will be shown in a table. SODA will then use this table to generate your dataset when you reach the "Generate dataset" step.

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Prepare-dataset/Specify-files/specify-files.gif" width="650">
</p>


2. Buttons located below the table allow users to complete actions quickly:
* **Save Table:** save the tables from "Specify dataset files" and "Specify metadata files" in a CSV format file for continuing later. 
* **Import Table:** import progress file you saved previously and continue organizing your dataset.
* **Clear Table:** remove all paths and descriptions from the table .
* **Preview:** get a preview of the dataset to see what it will look like once generated. The preview is created in a folder named 'Preview' and located in the 'SODA' folder on the user's computer. The files in the preview are mock files (0 kb) with only name and extension corresponding to the actual files specified in the tables under the 'Specify dataset files' and 'Specify metadata files' features.

## Notes

* Click on "Delete row" to remove any item from the table.
* Click on "Edit description" to include a description (available for files only) which will then be added to the corresponding manifest file if generated with SODA.
* Click on a header of the table to collapse the corresponding file/folder paths if you want a cleaner-looking workspace.

