## Checklist: prepare and submit SPARC datasets with SODA

This is the suggested workflow for preparing and submitting your SPARC datasets with SODA using the Free Form Mode features. All these steps are mandatory (unless marked otherwise) if you wish to satisfy the SPARC requirements. The list below contains exact instructions on what you need to do in the SODA UI to complete all of the above tasks.

### A. Prepare Dataset on Pennsieve (under the Manage Datasets tab of the Free Form Mode)

#### A1. [Connect your Pennsieve account with SODA](https://github.com/bvhpatel/SODA/wiki/Connect-your-Pennsieve-account-with-SODA). 

This is only required the first time you use SODA. This step will be automatically requested from you when you start SODA for the first time. You can also trigger this step manually by clicking the edit (pencil icon) button at the `current account` field in SODA. 
<p align="center">
  <img src="https://i.ibb.co/NCHPt4z/image.png" >
</p>

#### A2. [Create a new dataset](https://github.com/bvhpatel/SODA/wiki/Create-a-new-dataset) 

To create a new dataset on Pennsieve, use the `Create a new dataset` option under `Free Form Mode > Manage Datasets`.
<p align="center">
  <img src="https://i.ibb.co/BgV8Lvv/image.png" width="70%" >
</p>

You can then confirm your details in the account step and type out the name of the dataset you want to create on Pennsieve. 

<p align="center">
  <img src="https://i.ibb.co/GsTQqPh/image.png" width="70%" >
</p>

#### A3. [Make PI of the SPARC award the owner of the dataset](https://github.com/bvhpatel/SODA/wiki/Make-pi-owner-of-dataset)

Your dataset will require the PI of your award to be the owner of the dataset. You can use the feature `Make PI owner of dataset` under the `Manage Datasets` tab to accomplish this task. You will need to select the dataset that you want to change this status on by clicking on the pencil symbol next to `Current dataset`

<p align="center">
  <img src="https://i.ibb.co/tCGrjVG/image.png" width="70%" >
</p>

#### A4. [Give access to other members/teams who may need to contribute to the dataset](https://github.com/bvhpatel/SODA/wiki/add-edit-permissions) (note: optional)

Your dataset may require additional people or teams to be given permission to access the dataset. You can use the feature `Add/edit permissions` under the `Manage Datasets` tab to accomplish this task. You will need to select the dataset that you want to change this status on by clicking on the pencil symbol next to `Current dataset`. To learn more about the types of permissions and their restrictions, click [here](https://github.com/bvhpatel/SODA/wiki/add-edit-permissions).

<p align="center">
  <img src="https://i.ibb.co/0J1nC1t/image.png" width="70%" >
</p>

#### A5. [Add a subtitle](https://github.com/bvhpatel/SODA/wiki/add-edit-subtitle)

The subtitle will become the short description visible immediately under the title of your dataset once it is published.

You can use the feature `Add/edit subtitle` under the `Manage Datasets` tab to accomplish this task. You will need to select the dataset that you want to change this status on by clicking on the pencil symbol next to `Current dataset`. In the textbox, add two or three sentences (limit of 256 characters) that describe the content of your dataset such that it is possible to differentiate it from other datasets.

<p align="center">
  <img src="https://i.ibb.co/JFtVTDP/image.png" width="70%" >
</p>

#### A6. [Add a description](https://github.com/bvhpatel/SODA/wiki/add-edit-description)

You can use the feature `Add/edit description` under the `Manage Datasets` tab to accomplish add a description to your dataset. You will need to select the dataset that you want to change this status on by clicking on the pencil symbol next to `Current dataset`. In the textbox, provide a detailed description of your dataset. It is typically recommended to include three sections: Study Purpose, Data Collected, and Primary Conclusion. You can see published datasets on [sparc.science](https://sparc.science/) for inspiration.

<p align="center">
  <img src="https://i.ibb.co/3SYsQcK/image.png" width="70%" >
</p>

#### A7. [Upload a banner image](https://github.com/bvhpatel/SODA/wiki/Upload-a-banner-image)

You can use the feature `Upload a banner image` under the `Manage Datasets` tab to accomplish add a banner image to your dataset. You will need to select the dataset that you want to change this status on by clicking on the pencil symbol next to `Current dataset`. 

1. Click on "Edit banner image"
2. Click on "Import image" in the new pop-up window.
3. Select the image file you want to use as a banner image.
4. Crop the file as desired. Note that all banner images must be square, have a minimum display size of 512x512 px (1024x1024 px preferred), and have a maximum file size of 5 MB.
5. Click on "Save changes".

<p align="center">
  <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Manage-datasets/Add-metadata/banner-image.gif" width="650">
  </img>
</p> 

#### A8.  [Assign a license](https://github.com/bvhpatel/SODA/wiki/Assign-a-license)

You will need to assign the Creative Commons Attribution (CC-BY) License to your dataset, which is mandatory for all SPARC datasets. 

You can use the feature `Assign a license` under the `Manage Datasets` tab to accomplish this task. You will need to select the dataset that you want to change this status on by clicking on the pencil symbol next to `Current dataset`

<p align="center">
  <img src="https://i.ibb.co/Y01pYmp/image.png" width="70%">
  </img>
</p> 

### B. Prepare SPARC Metadata Files (under the Prepare Metadata tab of the Free Form Mode)

#### B1. [Prepare submission file](https://github.com/bvhpatel/SODA/wiki/create-submission.xlsx)

You can use the feature `Create submission.xlsx` under the `Prepare Metadata` tab to accomplish this task. 

SODA makes use of two resources to help you prepare the submission file rapidly and without errors:
1. The SPARC Airtable sheet as explained [here](Connect-your-Airtable-account-with-SODA).
2. The Data Deliverables document associated with your award. This document list the milestones and associated datasets as agreed between awardees and SPARC. In the submission metadata file, it is necessary to provide milestone and milestone completion dates associated with your dataset exactly as specified in the Data Deliverables document. This document is usually kept by the PI of the SPARC award or the award manager. Click [here](https://github.com/bvhpatel/SODA/wiki/How-to-get-your-data-deliverables-document) to find out more about it.

Add your Airtable account by clicking on the `Help me select my SPARC award from Airtable`

<p align="center">
  <img src="https://i.ibb.co/D9fX4Ns/image.png" width="70%">
  </img>
</p> 

Click `Yes` on the pop-up for adding an Airtable account connection. To find your Airtable key, please visit [your account](https://airtable.com/account) and click the `Generate API Key` button. If you see a `Regenerate API key option` you may click on the box with the dots to reveal your API key. 

<p align="center">
  <img src="https://i.ibb.co/nfsQMFv/image.png" width="70%">
  </img>
</p> 

You may then click on your requested SPARC award from the dropdown and click the 'Confirm' button

<p align="center">
  <img src="https://i.ibb.co/yPQXM3F/image.png" width="70%">
  </img>
</p>

To get your milestone information, please import your `DataDeliverables.docx` document into SODA. To import the document into SODA, click on the `Import milestones from my Data Deliverables Document`

<p align="center">
  <img src="https://i.ibb.co/FbzFPSq/image.png" width="70%">
  </img>
</p>

You can now click on the `Yes, Let's import it` button and then click on the `Browse here` field to select the path of your DataDeliverables.docx file. This will import all the relevant milestones and submission dates associated with that milestone

You can then select the `milestone(s)` and `completion date` you wish to include in the submission.xlsx file.

<p align="center">
  <img src="https://i.ibb.co/BnpK0J8/image.png" width="70%">
  </img>
</p>

Click on the `Generate` button and select where you want to store the submission.xlsx file on your computer. You may include this file when organizing your dataset in the later steps.

#### B2. [Prepare dataset description file](https://github.com/bvhpatel/SODA/wiki/create-dataset_description.xlsx)

You can find this feature under `Create dataset_description.xlsx` under the `Prepare Metadata` tab. 

SODA lets you quickly and accurately prepare the dataset_description metadata file which is mandatory for all SPARC datasets. SODA provides a convenient interface, which is more intuitive than the Excel spreadsheet template. It also makes use of information from your dataset on Pennsieve and the SPARC Airtable sheet to help you populate some of the fields easily. The expected structure of this file, generated automatically by SODA, is explained in our corresponding ["How to" page](https://github.com/bvhpatel/SODA/wiki/How-to-structure-the-dataset-description-metadata-file) if you would like to learn about it.

The subsequent interface divides the dataset description file into six convenient sections to facilitate your task. Go through them successively and populate the various fields as indicated (Mandatory fields are indicated in the user interface):

You may start by selecting the appropriate dataset from Pennsieve. Click on the `Help me select my Dataset from Pennsieve` option and select your dataset

<p align="center">
  <img src="https://i.ibb.co/BLcDLqn/image.png" width="70%">
  </img>
</p>

You may also use the Airtable sheet to automatically pull contributor information via SODA. Click on the `Help me with my award number and contributor information` under the `Award and Contributor Information` subsection in the user interface. You should be able to select your Award information at this step. 

<p align="center">
  <img src="https://i.ibb.co/R73vntP/image.png" width="70%">
  </img>
</p>

After the loading process is complete, you can click on `Add a contributor` and use the associated dropdown to fill the fields using information pulled from Airtable for the award. In the contributors' table, you can drag and drop rows to organize contributors in the order that they should appear in the dataset_description file. You can also remove/edit one with the respective delete/edit button.

<p align="center">
  <img src="https://i.ibb.co/5Y7kHR9/image.png" width="70%">
  </img>
</p>

You can then fill out the other fields in this interface and click on the `Generate` button to create the dataset_description.xlsx file on your computer.

#### B3. [Prepare subjects file](https://github.com/bvhpatel/SODA/wiki/Create-subjects.xlsx)

You can find this feature under `Create subjects.xlsx` under the `Prepare Metadata` tab. 

SODA lets you quickly and accurately prepare the subjects metadata file which is mandatory for all SPARC datasets. SODA provides a convenient interface, which is more intuitive than the Excel spreadsheet template. It also makes use of information from your dataset on Pennsieve, NCBI Taxonomy, Scicrunch, and protocols.io to help you populate some of the fields easily. The expected structure of this file, generated automatically by SODA, is explained in our corresponding ["How to" page](https://github.com/bvhpatel/SODA/wiki/How-to-structure-the-subjects-metadata-file) if you would like to learn about it.

Click on the `Add a subject button` to add a new item to the file. You can then add your `subject_id`, `pool_id`, and `experimental_group` if available.

In the `Species Information` section, enter your `Species` name into the field. SODA will automatically suggest and fill the correct scientific name based on your input

<p align="center">
  <img src="https://i.ibb.co/dgMNT99/image.png" width="70%">
  </img>
</p>

You may also type in your `Strain` name and SODA will automatically retrieve the correct RRID, required for the metadata file, in the background. 

<p align="center">
  <img src="https://i.ibb.co/mFGz3yt/image.png" width="70%">
  </img>
</p>

If you have any additional protocol information or other additional details regarding your subjects, enter those details in their relevant sections and click on the `Add subject` button. 

<p align="center">
  <img src="https://i.ibb.co/yVvSN5v/image.png" width="70%">
  </img>
</p>

You will be able to add new subjects or edit/delete existing subjects (if any). If at least 1 subject is added, a table of subjects will be provided with each row containing a subject and the tasks associated with it (Edit/Copy/Delete). 

You can copy information from a subject to another subject by clicking on the "Copy" <img src="https://i.ibb.co/cgxhGTX/image.png" alt="image" border="0"> icon and provide a new subject id.

In the subject table, click on the "pen" <img src="https://i.ibb.co/RzDL343/image.png" alt="image" border="0"> symbol next to a subject to edit information about an existing subject.

You can then click on the `Generate` button to create the subjects.xlsx file on your computer.

#### B4. [Prepare samples file](https://github.com/bvhpatel/SODA/wiki/Create-samples.xlsx)

You can find this feature under `Create samples.xlsx` under the `Prepare Metadata` tab. 

SODA lets you quickly and accurately prepare the samples metadata file which is recommended for SPARC datasets. SODA provides a convenient interface, which is more intuitive than the Excel spreadsheet template. It also makes use of information from your dataset on Pennsieve, NCBI Taxonomy, Scicrunch, and protocols.io to help you populate some of the fields easily. The expected structure of this file, generated automatically by SODA, is explained in our corresponding ["How to" page](https://github.com/bvhpatel/SODA/wiki/How-to-structure-the-samples-metadata-file) if you would like to learn about it.

Click on the `Add a sample button` to add a new item to the file. You can then add your `subject_id`, `sample_id`, `pool_id`, and `experimental_group` if available. 

The fields in this section are similar to the [subjects.xlsx](#b3-prepare-subjects-file) file generation feature for `species` and `strain` information.

You will be able to add new samples or edit/delete existing samples(if any). If at least 1 sample is added, a table of samples will be provided with each row containing a sample and the tasks associated with it (Edit/Copy/Delete). 

You can copy information from a sample to another sample by clicking on the "Copy" <img src="https://i.ibb.co/cgxhGTX/image.png" alt="image" border="0"> icon and provide a new sample_id.

In the samples table, click on the "pen" <img src="https://i.ibb.co/RzDL343/image.png" alt="image" border="0"> symbol next to a sample to edit information about an existing sample.

### C. Organize dataset according to the SPARC Dataset Structure (under the Prepare Datasets tab of the Free Form Mode)

#### Background

All SPARC datasets must follow the top-level SPARC folder structure imposed by the [SPARC Dataset Structure](https://docs.google.com/presentation/d/1EQPn1FmANpPsFt3CguU-JOQVMMlJsNXluQAK_gb2qVg/edit#slide=id.p1). This top-level folder structure is shown in the figure below. If your data organization doesn't follow this structure inherently, you can create it virtually with SODA and then generate it directly on Pennsieve. 

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Prepare-dataset/Specify-files/SPARC-dataset-structure.PNG" width="650">
<br/> 
  <i> Overview of the top level folder structure required for all SPARC datasets (taken from the <a href="https://docs.google.com/presentation/d/1EQPn1FmANpPsFt3CguU-JOQVMMlJsNXluQAK_gb2qVg/edit#slide=id.p1">instructions</a> prepared by the SPARC Curation Team). </i>
</img>
</p>

You can use the feature `Organize dataset` under the `Prepare Datasets` tab to accomplish this task. 

<p align="center">
  <img src="https://i.ibb.co/chCyxjX/image.png" width="70%">
  </img>
</p>

#### Step 1: Getting Started

Click on `Prepare a new dataset`. This option is used to start organizing and curating a new dataset. SODA will take you step-by-step through the curation process to organize your dataset, adding your metadata files, and generating your dataset onto Pennsieve.

#### Step 2: Specify high level folders

Select the high-level folder(s) to be included in your dataset. Refer to the description provided in the figure here about the content of each folder to determine which folder you need for your dataset. A high-level folder can only be included from Step 2 and removed from Step 3. You can always come back to this step to include more folders. 

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/high-level-folders-1.gif" width="650">
</p>

#### Step 3: Structure dataset files

Virtually structure your dataset using this interface as if you were organizing it on your computer but without actually modifying any local files. All your requested actions (files to be included, folders to be created, metadata information to be added, etc.) will be registered by SODA and only implemented when the dataset is generated during Step 6. 

* Go inside a folder by double-clicking on it.
* Import files/folders inside a folder using drag-and-drop or the "Import" menu located in the upper right corner.
* Create a new folder using the "New folder" button located in the upper right corner. Note that this is only possible inside a high-level SPARC folder. To create a new high-level SPARC folder, go back to Step 2.
* Rename files/folders using the right-click menu option "Rename".
* Remove files/folders using the right-click menu option "Delete".
* Move files/folders using the right-click menu option "Move".
* Multiple-select files/folders by either drag-selecting items or holding Ctrl and clicking items.

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/organize-step3-part1.gif" width="650">
</p>

* Use the "Details" option from the right-click menu to see the actual path of the file and include metadata (description, Additional Metadata) which will be included in the manifest files if you request SODA to generate them automatically for you (Step 5).
* Use the arrow located in the upper left corner to move up a folder. The current location in the dataset is indicated right next to the arrow.

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/organize-step3-part2-files.gif" width="650">
</p>

#### Step 4: Specify high level metadata files

Click on the applicable panel to include the high-level metadata files of your choice. Note that submission, dataset_description, and subjects files are mandatory for all datasets while the others are optional. 

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/organize-step4-metadata-files.gif" width="650">
</p>

#### Step 5: Request manifest files

To generate and include the mandatory manifest files automatically, simply toggle the option to "Yes". Note that any existing manifest files at the target location for generating the dataset will be replaced.

<p align="center">
  <img src="https://github.com/bvhpatel/SODA/blob/master/docs/documentation/Organize-dataset/request-manifests.PNG" width="650">
  </img>
</p>

#### Step 6: Generate dataset

Click on the `Generate directly on Pennsieve option` and confirm your account.

<p align="center">
  <img src="https://i.ibb.co/yybwhBH/image.png" width="70%">
  </img>
</p>
 
Select `I want to generate on an existing dataset`. In the next field, click on the `pencil` icon next to `Current dataset` and select the dataset that you created in [Step A2](#a2-create-a-new-dataset). 

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/generate-3.gif" width="650">
</p>

Let SODA know how to handle any existing files/folders specified in your dataset that may already exist on the selected Pennsieve dataset. You can use the `Replace` option for both since it is an empty dataset.

#### Step 7: Preview dataset

This step serves as a confirmation page before SODA generates your dataset. You can preview your dataset organization with specified SPARC metadata files and specified dataset generate options. This is how your dataset will look once it is generated either on Pennsieve or locally on your computer. To edit any details from this step, simply click on the Edit icon next to a section. This will bring you back to the associated section for edits.

When you are ready to generate your dataset, click the Generate button.

<p align="center">
  <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/preview-dataset.PNG" width="650">
  </img>
</p>