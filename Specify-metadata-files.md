## Background

This feature enables you to specify the metadata files you wish to include in your dataset: 
* Manifest files
* High-level metadata files

## How to

* Manifest files: To generate and include manifest files automatically, simply toggle the "Include auto-generated manifest files" option. Then, when you generate the dataset, a "manifest.xlsx" file will be added to each SPARC folder with the "filename", "timestamp", and "file type" fields automatically populated while the "description" field will be filled with the descriptions provided (if any) in the table during the "Specify dataset files" step. Any existing manifest files (from the user) will be ignored.

* High-level metadata files: Add them to the table by dragging and dropping on the header or using the file browser.

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Prepare-dataset/Specify-metadata/specify-metadata.gif" width="650">
</p>

## Notes 

1. Buttons to save and preview the structure of your dataset with specified metadata included:
* Save Table: save the tables from "Specify dataset files" and "Specify metadata files" in a CSV format file for continuing later.
* Preview: get a preview of the dataset to see what it will look like once generated with your specified metadata in the high-level folder. 

2. Only the following high-level metadata files are allowed:
* Either submission.xlsx or submission.csv
* Either dataset_description.xlsx or dataset_description.csv
* Either subjects.xlsx or subjects.csv
* Either samples.xlsx or samples.csv
* README
* CHANGES