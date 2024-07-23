Smabbler Portal is the main user interface for accessing and managing user account features and functionalities. 

The Beta stage portal is available via web browser -> [Smabbler Beta Portal](https://beta.cloud.smabbler.com).

Please see [this article](https://github.com/Smabbler/Docs/wiki/Account-&-Access#howToGetAccess) to learn how to access Smabbler Portal.

---

## Contents

- [1. Account & API access management](#accountAndApiManagement)
- [2. Text analysis](#textAnalysis)
- [3. API docs](#apiDocs)
- [4. Q-Lab](#qlab)
 
 ---


## 1. Account & API access management <a id="accountAndApiManagement"></a>

Account management can be done in the `Account` tab. The page provides essential details about the user profile, subscription and API key.

In the `User Information` section, you can find details from your registration, such as your name, company, job title, email address, account creation date.

In the `Subscription` section, you can check your current subscription plan, its status (active/inactive), the most recent update date and time and the subscription expiration date.


In the `API` section, you will find:
- API Url: The endpoint URL for accessing the API.
- API Key Status: The status of your API key (active/inactive/pending).
- API Key: Your unique API key.

The `ROLL API KEY` button allows you to invalidate your current API key and generate a new one if needed. Click [here](https://github.com/Smabbler/Docs/wiki/API-guide#132-how-to-roll-the-api-key-) for a quick guide how to do it.


![Account and API management](https://github.com/Smabbler/Docs/assets/171017870/0362f5c3-1d84-45c4-bfcd-68cd612b0de3)

## 2. Text analysis <a id="textAnalysis"></a>

Text analysis can be done in the `Analysis` tab in two ways:

- Single text analysis - page displayed by default after choosing the `Analysis` tab.

![text-analysis](https://github.com/Smabbler/Docs/assets/171017870/5bd76033-ccd8-42e3-8bce-6f5224a21b94)

- CSV text file analysis - click `CSV File` from the top bar sub menu after choosing the `Analysis` tab.

![csv-analysis](https://github.com/Smabbler/Docs/assets/171017870/7be29f5b-fe90-49be-8517-ae8ca12263f8)

You can find more details about analysis in the [Analysis Guide](https://github.com/Smabbler/Docs/wiki/Analysis-Guide).

__! Please note that single text and CSV file text analysis use the API under the hood, and you might be charged for usage!__

Typical API use flow (for every analyzed text):

 - initial request with analysis initialization -> `/analyze/initialize` endpoint
 - `/analyze/status` endpoint request(s) repeated every second until analysis is processed
 - final request for analysis result obtaining - `/analyze/result` endpoint

TIP: You can find more details about the API in the [API Guide](https://github.com/Smabbler/Docs/wiki/Api-guide).

## 3. API Docs <a id="apiDocs"></a>

In the `API` tab you can find API docs in standard Swagger UI:

![api-docs](https://github.com/Smabbler/Docs/assets/171017870/171b8760-138d-4d23-aea6-3e81c8f4c464)

By default, when your subscription is active and the API key is available, Swagger is configured to use your API key for authorization. You can observe that the padlock icon is closed:

![api-docs-padlock](https://github.com/Smabbler/Docs/assets/171017870/e82932d9-f02c-40a1-92d2-88ba3e7c5b19)

You can check and send some requests using the Swagger interface by selecting the endpoint, clicking the `Try it out` button, and then sending request by the `Execute` button.

Sample `/algorithm/versions` endpoint response:

![api-docs-request-without-key](https://github.com/Smabbler/Docs/assets/171017870/187d71ed-da7a-42ed-bea4-200e7dc126bf)

You can find more details about the API in the [API Guide](https://github.com/Smabbler/Docs/wiki/Api-guide).

## 4. Q-Lab  <a id="qlab"></a>

_Currently, Q-Lab is a research & development feature available in the alpha stage (please click [here](https://www.smabbler.com/alpha) to get more info)!_

Q-Lab is a powerful tool for creating custom language models for text labeling and classification in just a few simple steps.

To access, please select `Q-Lab` in the left-side menu.

At the beginning you will see:

![qlab](https://github.com/user-attachments/assets/0f6ca480-e25d-4d4f-bbb0-da23973b3c30)

In the initial view you can:

 - create new model by clicking the `CREATE NEW MODEL` button
 - go to the [model list](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide#1-model-list-) by clicking the `SHOW MY MODEL LIST` button
 - disable the initial view and show the regular interface by clicking the `Don't show this page anymore` button
 - view the quick guide in the bottom section

After choosing regular view, you will see your model list:

![qlab-regular-view](https://github.com/Smabbler/Docs/assets/171017870/a7c995b7-4dfe-4845-8bce-c85234c54983)

You can find more details about Q-lab in the [Q-Lab Guide](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide).
