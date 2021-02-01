## Background

All SPARC datasets must follow the top level SPARC folder structure imposed by the [SPARC Dataset Structure](https://docs.google.com/presentation/d/1EQPn1FmANpPsFt3CguU-JOQVMMlJsNXluQAK_gb2qVg/edit#slide=id.p1). This top level folder structure is shown in the figure below. If your data organization doesn't follow this structure inherently, you can create it virtually with SODA then either generate it locally on your computer or directly on Blackfynn (to avoid duplicating files locally). 

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Prepare-dataset/Specify-files/SPARC-dataset-structure.PNG" width="650">
<br/> 
  <i> Overview of the top level folder structure required for all SPARC datasets (taken from the <a href="https://docs.google.com/presentation/d/1EQPn1FmANpPsFt3CguU-JOQVMMlJsNXluQAK_gb2qVg/edit#slide=id.p1">instructions</a> prepared by the SPARC Curation Team). </i>
</img>
</p>

## How to 

### Step 1: Getting started

Select between the following 4 options to get started with your dataset curation process with SODA:
<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/getting-started.PNG" width="650">
<br/> 

1. **Prepare a new dataset:** Select this option if you want to start organizing and curating a new empty dataset. SODA will take you step-by-step through the curation process to organize your dataset, adding your metadata files, and generating your dataset onto Blackfynn.
1. **Continue with a previously initiated progress:** Select this option if you previously save your progress in SODA and would like to continue with your progress. 
1. **Continue with a local dataset:** Select this option if you have a local dataset stored on your computer that you want to continue working on. High-level SPARC existing folders and metadata files will be automatically extracted and loaded into SODA for your dataset organization.
1. **Continue with an existing Blackfynn dataset:** Select this option if you have an existing dataset on Blackfynn that you want to continue working on. High-level SPARC existing folders and metadata files will be automatically extracted and loaded into SODA for your dataset organization.

### Step 2: Specify high-level folders

Select the high-level folder(s) to be included in your dataset. Refer to the description provided in the figure above about the content of each folder to determine which folder you need for your dataset. Note that a primary folder is mandatory, while all other folders are optional based on your dataset content. A high-level folder can only be included from Step 2 while it can only be removed from Step 3. You can always come back to this step to include more folders. 

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/high-level-folders.gif" width="650">
</p>

### Step 3: Structure dataset files

Virtually structure your dataset using this interface as if your were organizing it on your computer but without actually modifying any local files. All your requested actions (files to be included, folders to be created, metadata information to be added, etc.) will be registered by SODA and only implemented when the dataset is generated during Step 6. 

* Go inside a folder by double-clicking on it.
* Import files/folders inside a folder using drag-and-drop or the "Import" menu located in the upper right corner.
* Create a new folder using the "New folder" button located in the upper right corner. Note that this is only possible inside a high-level SPARC folder. To create a new high-level SPARC folder, go back to Step 2.
* Rename files/folders using the right-click menu option "Rename".
* Remove files/folders using the right-click menu option "Delete".
* Move files/folders using the right-click menu option "Move".
* Multiple-select files/folders by either drag-selecting items or holding Ctrl and clicking items.

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/organize-folders.gif" width="650">
</p>

* Use the "Details" option from the right-click menu to see the actual path of the file and include metadata (description, Additional Metadata) which will be included in the manifest files if you request SODA to generate them automatically for you (Step 5).
* Use the arrow located in the upper left corner to move up a folder. The current location in the dataset is indicated right next to the arrow.

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/organize-files.gif" width="650">
</p>
                
### Step 4: Specify high-level metadata files

Click on the applicable panel to include the high-level metadata files of your choice. Note that submission, dataset_description, and subjects files are mandatory for all datasets while the others are optional. 

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/high-level-metadata.gif" width="650">
</p>

_**Note:**_ If you start with an existing local or Blackfynn dataset that has existing SPARC metadata files, these files will be automatically extracted and loaded here. Replace or remove these existing files by uploading a new file or simply remove it from this step.  

### Step 5: Request manifest files

To generate and include manifest files automatically, simply toggle the option to "Yes". Then, when you generate the dataset (Step 6), a "manifest.xlsx" file will be added to each high-level SPARC folder with the "filename", "timestamp", and "file type" fields automatically populated in the correct format while the "description" and "Additional Metadata" fields will be filled when specified during Step 3. Note that any existing manifest files at the target location for generating the dataset will be replaced.

### Step 6: Generate dataset

The dataset will be generated based on the information provided during the previous steps. It could be generated locally on your computer or directly on Blackfynn. 

If you select to generate your dataset locally, it will be generated at the desired location on your computer. No modifications will be made to the original files/folders specified during the previous steps.<br>
1. Select desired destination to generate the dataset on your computer. <br>
2. Enter the name of the new dataset (a folder with this name will be created at the selected destination). <br>
3. Click "Generate" to create your dataset.
<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/generate-locally.gif" width="650">
</p>

If you select to generate your dataset directly on Blackfynn, it will be generated on Blackfynn dataset with the specified structure. No modifications will be made to the original files/folders specified during the previous step.<br>
1. Select desired Blackfynn account from the drop-down list. <br>
2. Select to generate on a new Blackfynn dataset or to use an existing one. <br>
3.
a. If you select to generate on a new Blackfynn dataset, specify a name for it. 

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/generate-new-ds.gif" width="650">
</p>

b. If you select to generate on an existing Blackfynn dataset, select one from the drop-down list, and tell SODA how to handle any existing files/folders specified in your dataset that may already existing on the selected Blackfynn dataset. 

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/generate-existing.gif" width="650">
</p>
<br>

### Step 7: Preview dataset

This step serves as a confirmation page before SODA generates your dataset. You can preview your dataset organization with specified SPARC metadata files and specified dataset generate options. This is how your dataset will look once it is generated either on Blackfynn or locally on your computer.

When you are ready to generate your dataset, click the Generate button.  

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/preview.PNG" width="650">
<br/> 


_**Note:**_
* To edit any details from this step, simply click on the Edit icon next to a section. This will bring you back to the section for edits.
* Note that you must have "owner", "manager", or "editor" permissions on the Blackfynn dataset to generate your dataset directly there. You will automatically have "owner" permission if you decide to generate on a new dataset.




