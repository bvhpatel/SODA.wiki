This is the suggested workflow for preparing and submitting your SPARC datasets with SODA using the **Free Form Mode** features (accessible from the sidebar). All these steps are mandatory (unless marked otherwise) if you wish to satisfy the SPARC requirements. Once you complete these steps, your datasets will be curated according to the SPARC guidelines and summited to the SPARC Curation Team for review.

## A. Prepare Dataset on Pennsieve (under the Manage Datasets tab of the Free Form Mode)

### A1. Connect your Pennsieve account with SODA

This is only required the first time you use SODA. This step will be automatically requested from you when you start SODA if you haven't connected to Pennsieve. You can also trigger this step manually by clicking the edit (pencil icon <img src="https://i.ibb.co/W2HNCBh/image.png" alt="image" border="0">) button at any of the `Current account` fields in SODA. We would suggest using the one found under the `Create a new dataset` option at `Free Form Mode > Manage Datasets`.

<p align="center">
  <img src="https://i.ibb.co/NCHPt4z/image.png" >
</p>

### A2. Create a new dataset

To create a new dataset on Pennsieve, use the `Create a new dataset` option under `Free Form Mode > Manage Datasets`.
<p align="center">
  <img src="https://i.ibb.co/BgV8Lvv/image.png" width="70%" >
</p>

You can then confirm your details in the account step. Type out the name of the dataset you want to create on Pennsieve and click on `Create dataset`. 

<p align="center">
  <img src="https://i.ibb.co/GsTQqPh/image.png" width="70%" >
</p>

Note: You can use the navigation buttons in the bottom right corner of the app to go through all the mandatory steps needed to curate a dataset. These buttons will follow the same steps as detailed in this guide.

<p align="center">
  <img src="https://i.ibb.co/TLNBPdp/image.png" width="70%" >
</p>

### A3. Make PI of the SPARC award the owner of the dataset

By default, the creator of the dataset (you) is the owner. As per SPARC guidelines, the PI of your award needs to be the owner of the dataset. You can use the feature `Make PI owner of dataset` under the `Manage Datasets` tab to accomplish this task. The dataset you created during step A2 should be automatically selected (you can select another one by clicking on the pencil symbol next to `Current dataset`). Simply select your dataset PI from the dropdown list and click on `Make PI owner` (read and click `Yes` in the warning prompt) to make them the owner.

<p align="center">
  <img src="https://i.ibb.co/tCGrjVG/image.png" width="70%" >
</p>

### A4. Give access to other members/teams who may need to contribute to the dataset

Your dataset may require additional people or teams to be given permission to access the dataset. You can use the feature `Add/edit permissions` under the `Manage Datasets` tab to accomplish this task. Currently given permissions will be visible under `Current permissions`. To add additional permissions for teammates, click on `Add/edit user permissions`, select your teammate's name from the first dropdown list, select their desired permission/role from the second dropdown list, and click on `Add permissions for user`. Repeat to add more teammates. 

<p align="center">
  <img src="https://i.ibb.co/0J1nC1t/image.png" width="70%" >
</p>

If you need to learn more about the types of permissions and their restrictions, click [here](https://github.com/bvhpatel/SODA/wiki/add-edit-permissions).

### A5. Add a subtitle

You can use the feature `Add/edit subtitle` under the `Manage Datasets` tab to add a subtitle to your dataset. The dataset you created during step A2 should be automatically selected (you can select another one by clicking on the pencil symbol next to `Current dataset`). In the textbox, add two or three sentences (limit of 256 characters) that describe the content of your dataset and click on `Add subtitle`.

<p align="center">
  <img src="https://i.ibb.co/JFtVTDP/image.png" width="70%" >
</p>



### A6. Add a description

You can use the feature `Add/edit description` under the `Manage Datasets` tab to add a description to your dataset. The dataset you created during step A2 should be automatically selected (you can select another one by clicking on the pencil symbol next to `Current dataset`). In the textbox, provide a detailed description of your dataset and click on `Add description`. It is typically recommended to include three sections: Study Purpose, Data Collected, and Primary Conclusion. You can see published datasets on [sparc.science](https://sparc.science/) for inspiration.

<p align="center">
  <img src="https://i.ibb.co/3SYsQcK/image.png" width="70%" >
</p>

### A7. Upload a banner image

You can use the feature `Upload a banner image` under the `Manage Datasets` tab to add a banner image to your dataset. The dataset you created during step A2 should be automatically selected (you can select another one by clicking on the pencil symbol next to `Current dataset`). 

1. Click on "Edit banner image"
2. Click on "Import image" in the new pop-up window.
3. Select the image file you want to use as a banner image.
4. Crop the file as desired. Note that all banner images must be square, have a minimum display size of 512x512 px (1024x1024 px preferred), and have a maximum file size of 5 MB.
5. Click on "Save changes".

<p align="center">
  <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Manage-datasets/Add-metadata/banner-image.gif" width="650">
  </img>
</p> 

### A8. Assign a license

You can use the feature `Assign a license` under the `Manage Datasets` to assign the SPARC mandated Creative Commons Attribution (CC-BY) license to your dataset. The dataset you created during step A2 should be automatically selected (you can select another one by clicking on the pencil symbol next to `Current dataset`). Simply click on `Assign Creative Commons Attribution (CC-BY) license` to assign the license. 

<p align="center">
  <img src="https://i.ibb.co/Y01pYmp/image.png" width="70%">
  </img>
</p> 

## B. Prepare SPARC Metadata Files (under the Prepare Metadata tab of the Free Form Mode)

### B1. Prepare submission file

You can use the feature `Create submission.xlsx` under the `Prepare Metadata` tab to accomplish this task. Select `I want to prepare a new submission.xlsx file`, then fill out the three required fields for this metadata file.

1. Enter your award number. We recommend connecting your Airtable account with SODA so you can import your award number automatically and without error from the SPARC Airtable sheet (this will also come in handy later on when adding contributors to the dataset_description metadata file). To so that:
 
  * a. Click on `Click here to import my SPARC award from Airtable`

<p align="center">
  <img src="https://i.ibb.co/D9fX4Ns/image.png" width="70%">
  </img>
</p> 


  * b. Click `Yes` on the pop-up for adding an Airtable account connection. You need to enter your Airtable API key in SODA to connect your account. To find your Airtable key, please visit [your account](https://airtable.com/account) (login if necessary) and click the `Generate API Key` button. If you see a `Regenerate API key option` you may click on the box with the dots to reveal your API key. Copy it and paste it in the dedicated field in the SODA pop-up box (click `Yes` if a warning prompt shows up).

<p align="center">
  <img src="https://i.ibb.co/nfsQMFv/image.png" width="70%">
  </img>
</p> 

  * c. Select your SPARC award from the dropdown and click the 'Confirm' button

<p align="center">
  <img src="https://i.ibb.co/yPQXM3F/image.png" width="70%">
  </img>
</p>

2. Enter the milestone associated with your dataset and the corresponding completion date. The milestone and date should be exactly as reported in the Data Deliverables document associated with your award (see [here]() to find out more). We recommend that you import your Data Deliverables document in SODA to automatically extract milestone information. To do so:
  * a. Click on `Import milestones from my Data Deliverables Document`

<p align="center">
  <img src="https://i.ibb.co/FbzFPSq/image.png" width="70%">
  </img>
</p>

  * b. You can now click on the `Yes, let's import it` button in the first pop-up. In the second pop-up, click on the `Browse here` field to select the path of your Data Deliverable document. This will import all the relevant milestones and submission dates associated with that milestone

  * c. You can then select the `milestone(s)` and `completion date` associated with your dataset.

<p align="center">
  <img src="https://i.ibb.co/BnpK0J8/image.png" width="70%">
  </img>
</p>

Click on the `Generate` button and select where you want to store the submission.xlsx file on your computer. You will be asked to include this file when organizing your dataset in the later steps.

The expected structure of this file, generated automatically by SODA, is explained in our corresponding ["How to" page](https://github.com/bvhpatel/SODA/wiki/How-to-structure-the-submission-file) if you would like to learn about it.

### B2. Prepare dataset description file

You can find this feature under `Create dataset_description.xlsx` under the `Prepare Metadata` tab. Select `I want to prepare a new dataset_description.xlsx file`. The subsequent interface divides the dataset description file into six convenient sections to facilitate your task. Go through them successively and populate the various fields as indicated (Mandatory fields are indicated):

1. Dataset information

  * Dataset name: The name of the dataset you created during step A2 should be automatically listed. If not, click on the `Click here to select my dataset from Pennsieve` option and select your dataset.

<p align="center">
  <img src="https://i.ibb.co/BLcDLqn/image.png" width="70%">
  </img>
</p>

  * Brief description/subtitle of your dataset: This field should be populated automatically with the subtitle of your dataset. It is not required to change it.

2. Study information

  * Keywords: Provide at least three keywords (press `Enter` on your keyboard after each).

  * Provide the number of subjects and samples in your dataset (numerical value). 

3. Award and contributor information

  * Award number: Click on the `Click here to select my award number and import contributor info` and select your award.

<p align="center">
  <img src="https://i.ibb.co/pL7prLs/image.png" width="70%">
  </img>
</p>
  
  * Contributor Information: Click on Add contributor. In the new pop-up box, select the contributor from the list automatically pulled from the SPARC Airtable sheet. All the information should be automatically populated if it is available in the Airtable sheet. You only need to specify if the contributor is the contact person. Click on `Add contributor`. Repeat to add more contributors. In the contributors' table, you can drag and drop rows to organize contributors in the order that they should appear in the dataset_description file. You can also remove/edit one with the respective delete/edit buttons.

<p align="center">
  <img src="https://i.ibb.co/5Y7kHR9/image.png" width="70%">
  </img>
</p>

4. Protocol Information

Click on `Add a protocol` and enter the URL to your protocol on protocols.io. 

All other information is optional.

When done, click on the `Generate` button to create the dataset_description.xlsx file on your computer. You will be asked to include this file when organizing your dataset in the later steps.

The expected structure of this file, generated automatically by SODA, is explained in our corresponding ["How to" page](https://github.com/bvhpatel/SODA/wiki/How-to-structure-the-dataset-description-file) if you would like to learn about it.

### B3. Prepare subjects file

You can find this feature under `Create subjects.xlsx` under the `Prepare Metadata` tab. Click on `I want to start a new subjects file`, then click on `Add a subject`. In the new interface, enter first the unique subject ID for this subject. 

1. Experimental setup
Add the `pool_id` and `experimental_group` if applicable/available.

2. Species information

  * Sex: Select one
  * Species: Type and select the applicable option from the suggestions in the dropdown list. SODA will automatically fill with the correct scientific name defined by NCBI Taxonomy as per the SPARC requirements. If not pre-registered in SODA, click on the `Find the scientific name for xxx` dropdown option to look for the standard terminology of your species from the NCBI Taxonomy.  

You may just type the name of the animal and click on the dropdown option to get the correct species terminology.

<p align="center">
  <img src="https://i.ibb.co/PrGfGtV/image.png" width="70%">
  </img>
</p>

 * Strain: Similarly to the species, type and select the applicable options from the suggestions in the dropdown list. If not pre-registered in SODA, click on the `Click here to check xxx` dropdown option to look for the standard strain on [Scicrunch](https://scicrunch.org/resources) as per the SPARC requirements. SODA will automatically pull out the RRID and include it in your subjects file when it is generated.

You may use the predetermined options to retrieve the correct RRID for your metadata file.

<p align="center">
  <img src="https://i.ibb.co/p3jCkyP/image.png" width="70%">
  </img>
</p>

If SODA does not already have the strain within the suggestion, please click on the dropdown option to allow SODA to retrieve the appropriate RRIDs.

<p align="center">
  <img src="https://i.ibb.co/xhqNqM7/image.png" width="100%">
  </img>
</p>

* Exact age: enter a numerical value in the text field and select the unit from the dropdown list.

All other information is optional. When done, click on the `Add subject` button. The added subject will be included in a table of subjects. You can edit/delete/copy existing subjects from the table using the buttons in the last column.

If all the subjects in your dataset have the same characteristics, you can copy information from one subject to another by clicking on the "Copy" <img src="https://i.ibb.co/cgxhGTX/image.png" alt="image" border="0"> icon in the last column and providing the subject id for the new subject.

When all the subjects are added, click on the `Generate` button to create the subjects.xlsx file on your computer. You will be asked to include this file when organizing your dataset in the later steps.

The expected structure of this file, generated automatically by SODA, is explained in our corresponding ["How to" page](https://github.com/bvhpatel/SODA/wiki/How-to-structure-the-subjects-metadata-file) if you would like to learn about it.

### B4. Prepare samples file

You can find this feature under `Create samples.xlsx` under the `Prepare Metadata` tab. The interface is very similar to the [subjects.xlsx](#b3-prepare-subjects-file) file feature. Click on `I want to start a new samples file`, then click on `Add a sample`. In the new interface, enter first the subject ID for this sample is derived from, then enter the unique samples ID for this sample. 

1. Experimental setup

Enter applicable/available information. 

2. Specimen Information
  * Specimen type: Select one from the dropdown list
  * Specimen anatomical location: Type the location
  * Species/strain/age: Follow instructions from the [subjects.xlsx](#b3-prepare-subjects-file) file feature

All other information is optional. When done, click on the `Add sample` button. The added sample will be included in a table of samples. You can edit/delete/copy existing samples from the table using the buttons in the last column.

If all the samples in your dataset have the same characteristics, you can copy information from one sample to another by clicking on the "Copy" <img src="https://i.ibb.co/cgxhGTX/image.png" alt="image" border="0"> icon in the last column and providing the subject and sample ids for the new sample.

When all the samples are added, click on the `Generate` button to create the subjects.xlsx file on your computer. You will be asked to include this file when organizing your dataset in the later steps.

The expected structure of this file, generated automatically by SODA, is explained in our corresponding ["How to" page](https://github.com/bvhpatel/SODA/wiki/How-to-structure-the-samples-metadata-file) if you would like to learn about it.

## C. Organize dataset according to the SPARC Dataset Structure (under the Prepare Datasets tab of the Free Form Mode)

### Background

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

### Step 1: Getting Started

Click on `Prepare a new dataset`. This option is used to start organizing and curating a new dataset. SODA will take you step-by-step through the curation process to organize your dataset, adding your metadata files, and generating your dataset onto Pennsieve.

### Step 2: Specify high-level folders

Select the high-level folder(s) to be included in your dataset. Refer to the description provided in the figure here about the content of each folder to determine which folder you need for your dataset. A high-level folder can only be included from Step 2 and removed from Step 3. You can always come back to this step to include more folders. 

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/high-level-folders-1.gif" width="650">
</p>

### Step 3: Structure dataset files

Virtually structure your dataset using this interface as if you were organizing it on your computer but without actually modifying any local files. All your requested actions (files to be included, folders to be created, metadata information to be added, etc.) will be registered by SODA and only implemented when the dataset is generated during Step 6. 

These are some of the functions you can do while you are in this step.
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

#### Adding file descriptions (optional)

* Use the "Details" option from the right-click menu to see the actual path of the file and include metadata (description, Additional Metadata) which will be included in the manifest files if you request SODA to generate them automatically for you (Step 5).

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/organize-step3-part2-files.gif" width="650">
</p>

* Use the arrow located in the upper left corner to move up a folder. The current location in the dataset is indicated right next to the arrow.

### Step 4: Specify high-level metadata files

Click on the applicable panel to include the high-level metadata files of your choice. Note that submission, dataset_description, and subjects files are mandatory for all datasets. The samples file is mandatory if applicable. The other files are optional. 

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/organize-step4-metadata-files.gif" width="650">
</p>

### Step 5: Request manifest files

To generate and include the mandatory manifest files automatically, simply toggle the option to "Yes". Note that any existing manifest files at the target location for generating the dataset will be replaced.

<p align="center">
  <img src="https://i.ibb.co/68hdsVL/manifest-screenshot.png" width="650">
  </img>
</p>

### Step 6: Generate dataset

Click on the `Generate directly on Pennsieve option` and confirm your account.

<p align="center">
  <img src="https://i.ibb.co/yybwhBH/image.png" width="70%">
  </img>
</p>
 
Select `I want to generate on an existing dataset`. If your dataset is not already selected, click on the `pencil` <img src="https://i.ibb.co/W2HNCBh/image.png" alt="image" border="0"> icon next to `Current dataset` and select the dataset that you created in [Step A2](#a2-create-a-new-dataset). 

<p align="center">
 <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/generate-3.gif" width="650">
</p>

Let SODA know how to handle any existing files/folders specified in your dataset that may already exist on the selected Pennsieve dataset. You can use the `Replace` option for both if your dataset is empty.

### Step 7: Preview dataset

This step serves as a confirmation page before SODA generates your dataset. You can preview your dataset organization with specified SPARC metadata files and specified dataset generate options. This is how your dataset will look once it is generated either on Pennsieve. To edit any details from this step, simply click on the Edit icon next to a section. This will bring you back to the associated section for edits.

When you are ready to generate your dataset, click the Generate button. Wait here until the dataset is generated.

<p align="center">
  <img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Organize-dataset/preview-dataset.PNG" width="650">
  </img>
</p>

Once the dataset is generated, you will be prompted to share it with the Curation Team. Click on Yes

## D. Share with Curation Team (under the Disseminate Datasets tab of the Free Form Mode)

You can find this feature under `Share with Curation Team` under the `Disseminate Datasets` tab. The dataset you created during step A2 should be automatically selected (you can select another one by clicking on the pencil symbol next to `Current dataset`). Simply click on `Share now` to share your dataset with the Curation Team for review. You are now done! Wait to hear back from the Curation Team.