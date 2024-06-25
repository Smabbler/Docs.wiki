# Smabbler Portal

Smabbler Portal is main user interface for accessing and managing user account features and functionalities. 

Beta stage portal is available via web browser -> [Smabbler Beta Portal](https://beta.cloud.smabbler.com).

To get access please first create account [via AWS Marketplace](https://github.com/Smabbler/Docs/wiki/Aws-first-registration-guide).

---

## Table of contents

- [1. Portal functionalities](#functionalities)
  * [1.1. Account & API access management](#accountAndApiManagement)
  * [1.2. Text analysis](#textAnalysis)
  * [1.3. API docs](#apiDocs)
  * [1.4. Q-Lab](#qlab)
- [2. How to?](#howto)
  * [2.1. How to analyze single text?](#howToAnalyseText)
  * [2.2. How to analyze CSV text file?](#howToAnalyseCsv)
  * [2.3. How to get API Key?](#howToGetApiKey)
  * [2.4. How to roll API Key?](#howToRollApiKey)
  * [2.5. Change password?](#howToChangePassword)

 ---

## 1. Functionalities <a id="functionalities"></a>

In this section You will find details about portal functionalites.

### 1.1. Account & API access management <a id="accountAndApiManagement"></a>

Account management can be done in _Account_ tab. 

Here, You can find informations such as:

- User information(s) - Name, Email, etc.
- Subscription - type, status, last update and expiration time of current account subscription
- API - details about API Access - API url and API Key. 
  * If you suspect that your API key has been compromised, you should roll the key -> [How to roll API Key?](#howToRollApiKey)

![Account and API management](https://github.com/Smabbler/Docs/assets/171017870/0362f5c3-1d84-45c4-bfcd-68cd612b0de3)

### 1.2. Text analysis <a id="textAnalysis"></a>

Text analysis can be done in _Analysis_ tab in two ways:

- Single text analysis - page displayed by default after choosing _Analysis_ tab.  ([for beta stage click here](https://beta.cloud.smabbler.com/user/analysis/text))

![text-analysis](https://github.com/Smabbler/Docs/assets/171017870/5bd76033-ccd8-42e3-8bce-6f5224a21b94)

- CSV text file analysis - click _CSV File_ from top bar sub menu after choosing _Analysis_ tab. ([for beta stage click here](https://beta.cloud.smabbler.com/user/analysis/csv))

![csv-analysis](https://github.com/Smabbler/Docs/assets/171017870/7be29f5b-fe90-49be-8517-ae8ca12263f8)

Please note that only first 100 records from file will be analyzed, and file size cannot exceed 10 MB.

You can find more details about analysis in the [Analysis Guide](https://github.com/Smabbler/Docs/wiki/Analysis-Guide).

__! Please note that single text and CSV file text analysis uses API under the hood, and you might be charged for usage !__

Typical API use flow (for every analyzed text):

 - Initial request with analysis initialization -> `/analyze/initialize` endpoint
 - `/analyze/status` endpoint request(s) repeated every second until analysis processed
 - final request for analysis result obtaining - `/analyze/result` endpoint

You can find more details about API in the [API Guide](https://github.com/Smabbler/Docs/wiki/Api-guide).

### 1.3. API Docs <a id="apiDocs"></a>

In the _API_ tab you can find API docs in standard Swagger UI:

![api-docs](https://github.com/Smabbler/Docs/assets/171017870/171b8760-138d-4d23-aea6-3e81c8f4c464)

By default, when yours subscription is active and API key is available, swagger is configured to use your api key for authorization. You can observe that padlock icon is closed:

![api-docs-padlock](https://github.com/Smabbler/Docs/assets/171017870/e82932d9-f02c-40a1-92d2-88ba3e7c5b19)

You can check and send some requests using swagger interface by selecting endpoint, clicking _Try it out_ button, and then sending request by _Execute_ button.

Sample `/algorithm/versions` endpoint response:

![api-docs-request-without-key](https://github.com/Smabbler/Docs/assets/171017870/187d71ed-da7a-42ed-bea4-200e7dc126bf)

You can find more details about API in the [API Guide](https://github.com/Smabbler/Docs/wiki/Api-guide).

### 1.4. Q-Lab  <a id="qlab"></a>

**! Q-Lab is currently research & development feature which is available in alpha stage (please click [here](https://www.smabbler.com/alpha) to get more info)!**

Q-Lab is a powerful tool for creating custom language models for text labeling and classification in just a few simple steps.

To access, please select _Q-Lab_ in left side menu. ([Or click here](https://beta.cloud.smabbler.com/user/query))

At beginning you will see initial view:

![qlab-initial-view](https://github.com/Smabbler/Docs/assets/171017870/a2aa5320-d0c2-4bda-a577-68d029bec7d8)

In initial view you can:

 - create new model by clicking _CREATE NEW MODEL_ button
 - disable initial view and show regular interface by clicking _Don't show this page anymore_ button
 - view quick guide in bottom section

After choosing regular view you will see your's model list:

![qlab-regular-view](https://github.com/Smabbler/Docs/assets/171017870/a7c995b7-4dfe-4845-8bce-c85234c54983)

You can find more details about Q-lab in the [Q-Lab Guide](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide).

---

## 2. How to? <a id="howto"></a>

In this section you will find short tips on how to perform some actions.

### 2.1. How to analyze single text? <a id="howToAnalyseText"></a>

To analyze single text please open _Analysis_ tab:

![text-analysis](https://github.com/Smabbler/Docs/assets/171017870/d3e4fa4a-c0f0-4e0f-8b45-7b1a7239dc7b)

In _Step 1._ section select language model that will be used during analysis. You can choose between pre-defined and custom models.

In _Step 2._ section type text to analyze. If you choose pre-defined model, there will be buttons with sample texts.

Next, click `Analyze` button and wait for results:

![text-analysis-results](https://github.com/Smabbler/Docs/assets/171017870/9fca10ef-60bc-4fb2-9085-28907170c080)

For more details and results explanation please look [Here](https://github.com/Smabbler/Docs/wiki/Analysis-Guide)

### 2.2. How to analyze CSV text file? <a id="howToAnalyseCsv"></a>

To analyze CSV text file please open _Analysis_ tab and then, from top bar menu choose _CSV file_:

![csv-analysis](https://github.com/Smabbler/Docs/assets/171017870/3c34ad41-a463-4c07-8b7e-f033156107d0)

To load file, click `BROWSE ...` button and select file, or just drop file in upload area using local file browser.

After uploading, select ID (`Step 1.`) and text (`Step 2.`) column in configurator. You can preview CSV file content by clicking `Preview csv` button.

If you want other column(s) to be included in analysis results you can select these column(s) in `Step 3`.

![csv-analysis-column-config](https://github.com/Smabbler/Docs/assets/171017870/374a8b9c-ce5e-4071-8e13-97e649287001)

To continue, click `Load` button. Next, select which language model should be used to text analysis:

![csv-analysis-model-select](https://github.com/Smabbler/Docs/assets/171017870/fbdb10e8-b937-44f8-be7e-f406743bb523)

Finally, run analysis by clicking `Analyze` button and wait for completion.

In last view you can review analysis results:

![csv-analysis-results](https://github.com/Smabbler/Docs/assets/171017870/37c1d21c-51ae-4db3-8ba2-11ca57d75352)

For more details and results explanation please look [Here](https://github.com/Smabbler/Docs/wiki/Analysis-Guide)

### 2.3. How to get API Key? <a id="howToGetApiKey"></a>

To get your API key go to _Account tab_. API key can be found in `API` section. 

If everything is OK, key status should be `Active` and key value can be viewed od copied using built-in buttons:

![account-api-key](https://github.com/Smabbler/Docs/assets/171017870/4966b4d8-a32f-4e3a-846c-190ab2d6d622)

If your subscription is not active key may be unavailable or not active:

![account-api-key-inactive](https://github.com/Smabbler/Docs/assets/171017870/aa021748-5928-4601-b030-6ab374a71370)


### 2.4. How to roll API Key? <a id="howToRollApiKey"></a>

If you suspect that your API key has leaked or been compromised, you should roll the key. 

Doing so will invalidate your current API key and create new one.

To roll API key open _Account tab_, and then in _API_ section clik `ROLL API KEY` button:

![account-api-key-roll](https://github.com/Smabbler/Docs/assets/171017870/3a40d690-91be-4f6c-b5c6-20d8df41b05d)

After clicking, confirmation dialog will pop-up. If you are sure, please confirm key roll:

![account-api-key-roll-dialog](https://github.com/Smabbler/Docs/assets/171017870/80199d8c-1e9b-4a3e-8e9d-d94d3a1ecea9)

After that, key status will change to `Pending` for few moments, to later new key become available:

![account-api-key-roll-pending](https://github.com/Smabbler/Docs/assets/171017870/3fd7ff8d-9cb4-498a-859d-c3ed1e0a1a63)

![account-api-key-roll-new-key](https://github.com/Smabbler/Docs/assets/171017870/ffa5c1ef-d6d1-4917-9016-801748ebe5cd)

Please note that API key creation timestamp will also update, which can be used for key identification.

### 2.4 How to change password? <a id="howToChangePassword"></a>

Password change can be performed in authentication view. If you are logged in, please first logout. 

To change password click `Log in` button in home page, and then in authentication view click `Forgot your password?` and follow password changing steps:


- Click on the "LOG IN" button.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/51f7a172-3cba-4419-84ca-bbd59f4001e9)
- Next, click on "Forgot your password?".

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/e7eae940-6486-4b3b-ab89-f3ad569641b9)

- Then, press "Reset my password".

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/5d90016a-e269-47f9-adb9-8c4e1065dce3)
- You should receive an email with a reset code in 5 minutes.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/63d5b5b0-218c-40fa-91fa-94aee9a386c7)

- Enter the code provided in the email into the "Code" field and then provide your new password. Click on "Change Password".

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/c859999f-3d00-43b6-8dc5-9d4dad35792b)

- You can now log in with your new password by clicking "Sign in".

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/84251867-6e38-4c84-addd-82dd1fc84bfa)




