## About this feature

Under this feature, SODA lets you quickly and accurately prepare the dataset_description.xlsx file to include in your dataset. SODA will lead you through the sections and generate the file based on the information you provide in the previous feature "Provide award information". 

The dataset_description file is divided into 4 sections to complete for your convenience:
* Dataset Info: Information about your dataset such as:

  1. Name: Descriptive title for the data set.
  2. Description: Brief description of the study and the data set.
  3. Keywords: A set of 3-5 keywords other than the above that will aid in search
  4. Number of samples: Number of unique samples in this dataset, should match samples metadata file. Set to zero if there are no samples.
  5. Number of subjects: Number of unique subjects in this dataset, should match subjects metadata file.

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/src/assets/documentation/dataset-info.gif" width="650">
</p>

* Contributor Info: Information about the contributors to your dataset

  1. Award Information: Funding sources
  2. Acknowledgments: Acknowledgments beyond funding and contributors
  3. Contributor Information: Any contributors to the dataset. Information includes: Contributor, ORCID ID, Contributor Affiliation, Contributor Role, Contact Person. 

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/src/assets/documentation/contributor-info-1.gif" width="650">
</p>

* Article(s) and protocol(s): Information about related articles and protocols.

  1. Originating Article DOI: DOIs of published articles that were generated from this dataset
  2. Protocol URL or DOI: URLs (if still private) / DOIs (if public) of protocols from protocols.io related to this dataset
  3. Additional links: URLs of additional resources used by this dataset (e.g., a link to a code repository)

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/src/assets/documentation/link-info.gif" width="650">
</p>

* Completeness Info:

  1. Completeness of dataset: Is the data set as uploaded complete or is it part of an ongoing study? 
  2. Parent dataset ID: If this is a part of a larger data set, or references subjects or samples from a parent dataset, what was the accession number of the prior batch.
  3. Title for complete dataset: Give a provisional title for the entire dataset.
  4. Metadata Version: 1.2.3 (This entry cannot be changed).

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/src/assets/documentation/completeness-info.gif" width="650">
</p>

Tips:

* Hover to the tooltips - (i) symbol - next to each field for more information about how to fill it in.  
* For fields such as Keywords, Contributor Roles, Originating DOI, and Protocol URL or DOI where multiple entries can be entered, hit Enter or "," after each entry to make it a SODA-readable entry.
* For "Contributors information", click "Add" to add contributors to SODA's contributor table for easy control. Each contributor added to the table will be added your dataset_description file. You can drag and drop contributors in the order that they should appear in the dataset_description file.

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/src/assets/documentation/contributor-info-2.gif" width="650">
</p>

* For "additional links", click on "Add" to register specified link and a link description to SODA's Additional Link table. All links and descriptions added to the table will be included in your dataset_description file. 