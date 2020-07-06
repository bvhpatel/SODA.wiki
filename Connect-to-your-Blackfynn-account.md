## Background

SPARC uses the [Blackfynn](https://www.blackfynn.com/) platform to store data and metadata files as well as append additional metadata. All SPARC researchers must thus share their data on Blackfynn. When using SODA for the first time, you will have to connect your Blackfynn account with SODA to use Blackfynn related functionalities implemented in SODA.

## How to

* Enter your key name, API key, and API secret in the corresponding fields under "Add new account" then click on "Add account". Follow the instructions on the [Blackfynn help page](https://help.blackfynn.com/en/articles/1488536-creating-an-api-key-for-the-blackfynn-clients) to get a key name, API key, and API secret.

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Manage-datasets/Connect-to-BF/connect-to-blackfynn.gif" width="650">
</p>

* If added successfully, the account key name will appear in the drop down list under "Select existing account".

* SODA will pull a list of your datasets from your Blackfynn account. You can filter visible datasets in the SODA interface based on your permission on the dataset. The default filter is "All" that shows you all the datasets for which you have permissions. It may take some time (1-2 minutes) to load the datasets initially since we have to check permissions one by one (there is no faster way currently). You can then change the filter to more specific permissions (owner, manager, editor, viewer).

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Manage-datasets/Connect-to-BF/select-existing-BF-account.gif" width="650">
</p>

## Note

* During subsequent use, SODA will automatically connect to the account you were connected to last time. If you have multiple Blackfynn accounts registered in SODA (e.g., one for the SPARC consortium organization and one for your lab's organization) you can switch between them under "Select existing account". Click on "Switch Account" to see all available accounts then select the desired one in the dropdown list.

* Selecting an account under "Select existing account" is necessary to use any feature of SODA related to Blackfynn.

* The account key and secret for your Blackfynn account(s) will be stored on your computer only, so neither the SODA Team nor anyone else besides you will have access to your Blackfynn account(s).