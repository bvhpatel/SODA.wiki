## Background

SPARC uses the [Pennsieve](https://app.pennsieve.net/) platform to store data and metadata files as well as append additional metadata. All SPARC researchers must thus share their data on Pennsieve. When using SODA for the first time, you will have to connect your Pennsieve account with SODA to use Pennsieve related functionalities implemented in SODA.

SODA supports connections to Pennsieve via your Pennsieve login details. If you would like to use this method, please click [Editing Connect your Pennsieve account with SODA](https://github.com/bvhpatel/SODA/wiki/Connect-your-Pennsieve-account-with-SODA)

## How to

1. Click on any features (e.g. Create a new dataset) under Manage Datasets.
2. Click on the edit symbol next to "Current account".
3. In the new pop-up window click on "I want to connect with an API key instead" at the bottom of the pop-up.
4. Follow the instructions on the [Pennsieve help page](https://docs.pennsieve.io/docs/configuring-the-client-credentials) to get a key name, API key, and API secret from your Pennsieve account. Make sure you are under the "SPARC Consortium" organization on Pennsieve when you generate the API key and secret. 

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Manage-datasets/Connect-to-BF/consortium-bf-account.PNG" width="650">
</p>

4. Enter your key name, API key, and API secret in the corresponding fields then click on "Add". 

<p align="center">
<img src="https://github.com/bvhpatel/SODA/raw/master/docs/documentation/Manage-datasets/Connect-to-BF/connect-to-blackfynn.gif" width="650">
</p>

## Note

* During subsequent uses, SODA will automatically connect to the Pennsieve account you were connected to the last time. 

* The account key and secret for your Pennsieve account(s) will be stored on your computer only, so neither the SODA Team nor anyone else besides you will have access to your Pennsieve account.