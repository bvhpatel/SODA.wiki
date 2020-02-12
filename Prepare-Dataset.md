This UI will walk you step by step through the data preparation process. The following options that are described:
1. Specify dataset files
1. Handle file format conversion
1. Specify metadata files
1. Validate dataset before generating
1. Generate dataset

The first four options permit the selection of desired actions on the dataset which can then be applied under "Generate dataset" (nothing is actually generated before that step).

## Specify dataset files
During this step, you can specify the files/folders that you want to include in each SPARC folder of your dataset. The paths of the files/folders you decide to include will be shown in a table (where each header corresponds to one SPARC folder, and the "main" header corresponds to the main dataset folder containing all SPARC folders). The program will then use this table to generate your dataset when you reach the "Generate dataset" step.
There are several ways to do that:

1. Drag and drop here
1. Select files
1. Select folders
1. Save table
1. Import table
1. Clear table
1. Preview

#### Drag and Drop or select files/folders

Path of dragged or selected files/folder will appear in the table, below the corresponding header.

Click on "Delete row" to remove any item from the table.

You can add a description for each of the files in the table which will then be added to the manifest file.

* Click on "Edit description" next to the path to add a description.
* Enter the description in the textbox.
* Click on "Save" to record.

Click on a header of the table to collapse the corresponding rows with file/folder paths if you want a cleaner looking work space.

#### Save table
You can save your dataset organization progress by saving the table as a CSV file.
* Click on "Save table" and browse to the desired location to save all the paths from the table into a CSV file.
* Saved file will contain all the paths as well as descriptions.
* Saved file could be edited through a CSV editor (e.g. MS Excel) to manually include paths and descriptions.

#### Import table
Import previously saved organization.
* Click on "Import table"
* Select previously saved progress (see explanation of "Save table" button above).
* Paths will be added to the table along with the description (see previously for explanation of "description"). The paths/descriptions already in the table will not be removed.

#### Clear table
You can clear ALL information contained in the table by clicking on "Clear table". Use this option when you want to remove all paths and descriptions from the table and start fresh.

#### Preview
You can conveniently preview file organization to ensure it’s organized as desired before the actual dataset is created during the "Generate dataset" step.
* Click on "Preview" to view the file structure of the dataset you organized.
* All the files/folders displayed are mock files which resemble the original files but don’t take up any space on the user’s computer.

Then you can click on next step to move to handle file format conversion.

## Handle file format conversion
## Specify metadata files
During this step, you can specify the metadata files you wish to include in your dataset:

* manifest files

  To include manifest files, simply check the "Include auto-generated manifest files" box. A "manifest.xlsx" file will be 
  added to each SPARC folder with the "filename", "timestamp", and "file type" fields automatically populated while the 
  "description" field will be filled with the descriptions provided (if any) in the table during the "Specify dataset 
  files" step.
* Metadata files

  For all other files, there are two options:

  - Drag and drop here 
  - Select files  

You can preview requested metadata files by clicking on preview bottom and they will then be included in the dataset during the "Generate dataset" step. 


## Validate dataset before generating
## Generate dataset
Once you have selected all desired actions from the previous steps, you can apply them here through one of the two options explained below.
### Create new dataset on computer
If this option is selected, existing dataset will be copied and the requested actions will be applied to a new folder created at a desired location. No modifications will be made to the original dataset.
* Click on "Select destination" to navigate to the desired location of the new dataset or enter the path directly in the textbox. Only a folder can be selected.
* Enter the name of the new dataset (a folder with this name will be created at the selected destination)
* Click "Generate" to apply requested actions.

### Create new dataset directly on Blackfynn
If this option is selected, selected files and folders from local system will be uploaded to the corresponding Blackfynn dataset along with the requested metadata files. No modifications will be made to the original dataset.
* Select one of the accounts from the "Select Account" drop-down list.
* Select one of the datasets from the "Select Blackfynn dataset for uploading" drop-down list.
* Click on ’Generate’ to start uploading the files and folders on to your Blackfynn dataset.

### Progress bar
A progress bar will keep you updated about the dataset generation.
