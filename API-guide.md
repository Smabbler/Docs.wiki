Smabbler API is an internet-facing REST API that allows you to analyze text using Smabbler language models.

---

## Contents

* [1. API Overview](#apiOverview)
  * [1.1. API fundamentals](#apiOverview)
  * [1.2. API endpoints](#apiEndpoints)
  * [1.3. API key](#apiKey)
    * [1.3.1. How to get the API Key?](#howToGetApiKey)
    * [1.3.2. How to roll the API Key?](#howToRollApiKey)
  * [1.4. Analysis statuses](#analysisStatuses)
  * [1.5. Language models](#languageModels)
  * [1.6. Limits and quotas](#limitsQuotas)
  * [1.7. API billing](#apiBilling)
* [2. Typical API use](#apiTypicalUse)
  * [2.1. Prerequisites](#apiTypicalUsePrerequisites)
  * [2.2. Typical use example](#apiTypicalUseExample)
    * [2.2.1. Initialize analysis](#apiTypicalUseExampleInitialize)
    * [2.2.2. Check analysis status](#apiTypicalUseExampleStatus)
    * [2.2.3. Fetch analysis results](#apiTypicalUseExampleResults)
---

## 1. API Overview <a id="apiOverview"></a>

### 1.1. API fundamentals <a id="apiFundamentals"></a>

- Each text analysis in the Smabbler API is a separate unit, which is identified by a unique `OperationId`. Currently, the API supports only a single text analysis per operation / request.

- Text analysis using the Smabbler API is done asynchronously, by sending separate REST requests for initializing the analysis and acquiring the results separately.

- Access to the API is granted via an API key, which is assigned to a Smabbler Portal Account. More details can be found in the [API key](#apiKey) section.

- The analysis can be done using one of the pre-defined language models ([!link to models desc needed!](https://link.to/models)) or a custom model built using Q-Lab ([see more info about Q-Lab](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide)).

- There are certain API limits and quotas, which can be reviewed [here](#limitsQuotas).

### 1.2. API endpoints <a id="apiEndpoints"></a>

Swagger API docs can be found in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#apiDocs).

The Smabbler API has 4 endpoints divided into two groups:
  - _/analyze_
    - `/analyze/initialize` (POST) - used to initialize text analysis. Requires the text to be analyzed and a language model identifier as a parameter. Returns a unique `OperationId` analysis identifier.
    - `/analyze/status` (POST) - returns the status of the text analysis. Requires the `OperationId` identifier as a parameter. Click [here](#analysisStatuses) to view the possible statuses.
    - `/analyze/result` (POST) - returns the result of the text analysis (if available). Requires the `OperationId` identifier as a parameter.
  - _/algorithm_
    - `/algorithm/versions` (GET) - returns a list of available pre-defined language models.

The base API url can be found in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#11-account--api-access-management-).

### 1.3. API key <a id="apiKey"></a>

Access to the Smabbler API is granted via an API Key. Each request must have an API key value set as `x-api-key` header value.


The API key is assigned to a Smabbler account and can be found in Smabbler Portal -> `Account` tab.

Please note that the API key is secret and must be treated appropriately to minimize the risk of leakage.
However, if you suspect that your API key has been compromised, you can roll your API key. Key roll will invalidate the current one and generate new key value. API Key roll can be done in Smabbler Portal -> `Account` tab.

By default, API key has an infinite lifetime. It can be disabled in two cases:

- if the key has been rolled
- if the account subscription has expired or ended

#### 1.3.1. How to get the API Key? <a id="howToGetApiKey"></a>

To get your API key go to the `Account` tab. The API key can be found in the `API` section. 

If everything is OK, the key status should be `Active`. The key value can be viewed or copied using built-in buttons:

![account-api-key](https://github.com/Smabbler/Docs/assets/171017870/31814111-8068-47d3-b50d-752f1c0987c5)

If your subscription is not active, the key may have the status unavailable or inactive:

![account-api-key-inactive](https://github.com/Smabbler/Docs/assets/171017870/e95fa454-22d0-4469-be85-fee62b968193)

#### 1.3.2. How to roll the API Key? <a id="howToRollApiKey"></a>

If you suspect that your API key has leaked or been compromised, you should roll the key. 

Doing so will invalidate your current API key and create a new one.

To roll API key open `Account` tab, and then in `API` section click on the `ROLL API KEY` button:

![account-api-key-roll](https://github.com/Smabbler/Docs/assets/171017870/37ec92d1-986e-43d1-8ff0-a175404cd3de)

After clicking, a confirmation dialog will pop-up. If you are sure, please confirm the key roll:

![account-api-key-roll-dialog](https://github.com/Smabbler/Docs/assets/171017870/744b582d-cc61-4575-90a9-0fc68b901679)

After that, the key status will change to `Pending` for a few moments, until the new key becomes available:

![account-api-key-roll-pending](https://github.com/Smabbler/Docs/assets/171017870/8108bdab-fdcf-419c-9ac7-b39a95ff5832)

![account-api-key-roll-new-key](https://github.com/Smabbler/Docs/assets/171017870/88c0ddd8-9b84-4a11-aeea-bd26b69468f9)

Please note that the API key creation timestamp will also update, which can be used for key identification.

### 1.4. Analysis statuses <a id="analysisStatuses"></a>

There are five valid analysis statuses:

- `initialized` -> the analysis was initialized
- `assigned`   -> the analysis was assigned to a processing node and is waiting to be processed
- `processed`  -> the analysis was processed and results are waiting  
- `failed`     -> the analysis failed due to a reason mentioned in the _message_ part of the response
- `unknown`    -> the status of the analysis is unknown.

During normal operation, four statuses (`initialized` | `assigned` | `processed` | `failed`) are used to represent the state of the analysis.

The `unknown` status is given only in case of the most critical issues and usually requires contacting support.

### 1.5. Language models <a id="languageModels"></a>

The Smabbler API can be used to analyze text using a variety of language models, which are divided into two main groups:

- _pre-defined_ - ready-to-use language models prepared by Smabbler. The list of currently available language models can be obtained from `/algorithm/versions` endpoint

- _custom_ - custom language models, tailored to specific needs. These can be built using [Q-lab](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide).

The language model used for analysis can be set during the `/analyze/initialize` request under the `algorithmVersion` field. The possible value depends on model type:

- for _pre-defined_ models - use the model name returned from `/versions` endpoint
- for _custom_ model - use the unique model ID, which can be copied from [Q-Lab Model list](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide#11-model-list-)

### 1.6. Limits and quotas <a id="limitsQuotas"></a>

There are the following limits and quotas for API usage, depending on the access (API key) type:

- for free early access:
  * max 10 requests per second
  * max 1 concurrent request
  * max 100000 requests per month
  * max analyzed text length (sent in the `/analyze/initialize` request) - 4000 characters

- for paid regular access:
  * max 10 requests per second
  * max 1 concurrent request
  * max 100000 requests per month
  * max analyzed text length (sent in the `/analyze/initialize` request) - 4000 characters

Learn more about the free and regular access types [here](https://github.com/Smabbler/Docs/wiki/Account-&-Access#1-how-to-get-access-to-smabbler-).

### 1.7. API billing<a id="apiBilling"></a>

Currently the API billing depends on the API key (subscription type):

- for free early access - API usage is free
- for paid regular access - API usage costs as defined in the [AWS Marketplace product](https://aws.amazon.com/marketplace/pp/prodview-slsrmfr7mpwuw).

Click [here](https://github.com/Smabbler/Docs/wiki/Account-&-Access#howToGetAccess) to learn more about Smabbler access types.

---

## 2. Typical API use <a id="apiTypicalUse"></a>

In this section, you will find a typical API use example. We will analyze the text `Power is not passing.` using the `productnoise` model.

### 2.1. Prerequisites <a id="apiTypicalUsePrerequisites"></a>

To use the API you will need:

- an active API key (see more about the API key [here](#apiKey)). The key value must be sent in every request in `x-api-key` header value.
- a REST API / HTTP client. For example purposes, we will use Swagger embedded in the [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#apiDocs), but you can use any other client like [Postman](https://www.postman.com/), [Insomnia](https://insomnia.rest/), [curl](https://curl.se/), etc.

### 2.2 Typical use example <a id="apiTypicalUseExample"></a>

For example purposes, Swagger embedded in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#apiDocs) will be used as API client.

#### 2.2.1. Initialize analysis <a id="apiTypicalUseExampleInitialize"></a>

Each analysis in the Smabbler API must start with an `/analyze/initialize` POST request. This request will initialize the analysis in the Smabbler API system. 

The following parameters should be included in the JSON request body:


- `algorithmVersion` - the language model identifier used for the analysis (see more about language models [here](#languageModels)). For example purposes, set the value to `productnoise`.
- `text` - the text to analyze. For example purposes, set the value to `Power is not passing.`.

![obraz](https://github.com/Smabbler/Docs/assets/171017870/6e8b3483-9588-427c-bfdd-4c70a7b4027d)

Send the request and wait for the response:

![obraz](https://github.com/Smabbler/Docs/assets/171017870/937bbfdc-0d0f-416e-b973-d325eadc7ed7)

At this stage, the analysis was initialized by Smabbler system. The request result contains an `operationId` field, which is a unique analysis identifier. This identifier is needed for analysis status checks and / or analysis results gathering.

#### 2.2.2. Check analysis status <a id="apiTypicalUseExampleStatus"></a>

After initializing the analysis you can check its status. You will need the `operationId` identifier from the previous step (`/analysis/initialize` request response).

To check the analysis status, send `/analyze/status` POST request with the `operationId` identifier set in the JSON body:

![obraz](https://github.com/Smabbler/Docs/assets/171017870/d52edcda-a9fb-44b8-abaf-d066fb1c4044)

Send the request and wait for the response:

![obraz](https://github.com/Smabbler/Docs/assets/171017870/8e575db4-4912-4882-a662-48a836426f37)

Observe the `status` field in the response (see [Analysis statuses docs](#analysisStatuses) to find out more about statuses). In our example, the analysis is in `processed` status and we can acquire the results.


#### 2.2.3. Fetch analysis results <a id="apiTypicalUseExampleResults"></a>

If the analysis has been completed and the status is `processed`, you can fetch the analysis results. You will need the operationId identifier from the previous step (/analysis/initialize request response).

To fetch the results, send an `/analyze/result` POST request with the `operationId` identifier set in the JSON body:

![obraz](https://github.com/Smabbler/Docs/assets/171017870/9e910786-0e4e-4559-82ab-f61e5603a850)

Send the request and wait for the response:

![obraz](https://github.com/Smabbler/Docs/assets/171017870/1a3efd33-4624-44ba-b0c1-7720b574c0f1)

The analysis results can be found in the `result` field of JSON response body. Click [!here! docs needed](https://link.to/result/docs) to view the results structure docs.