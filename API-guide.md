# Smabbler API

Smabbler API is internet facing REST API allowing to analyze text using Smabbler language models.

---

## Table of contents

* [1. API Overview](#apiOverview)
  * [1.1. API fundamentals](#apiOverview)
  * [1.2. API endpoints](#apiEndpoints)
  * [1.3. API key](#apiKey)
  * [1.4. Analysis statuses](#analysisStatuses)
  * [1.5. Language models](#languageModels)
  * [1.6. Limits and quotas](#limitsQuotas)
  * [1.7. API billing](#apiBilling)
* [2. API typical use](#apiTypicalUse)
  * [2.1. Prerequisites](#apiTypicalUsePrerequisites)
  * [2.2. Typical use example](#apiTypicalUseExample)
    * [2.2.1. Initialize analysis](#apiTypicalUseExampleInitialize)
    * [2.2.2. Check analysis status](#apiTypicalUseExampleStatus)
    * [2.2.3. Fetch analysis results](#apiTypicalUseExampleResults)
---

## 1. API Overview <a id="apiOverview"></a>

### 1.1. API fundamentals <a id="apiFundamentals"></a>

- Each text analysis in Smabbler API is a separate unit, which is identified by unique `OperationId`. Currently, API supports only single text analysis per operation / request.

- Text analysis using Smabbler API can be done in asynchronous way, by sending separate REST requests for initializing analysis, and separate for results acquiring.

- Access to API is granted by API key, which is assigned to Smabbler Portal Account. More details can be found in [API key](#apiKey) section.

- Analysis can be done using one of pre-defined language models ([!link to models desc needed!](https://link.to/models)) or custom model built using Q-Lab ([See more info about Q-Lab](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide)).

- There are some API limits and quotas, which can be reviewed [here](#limitsQuotas).

### 1.2. API endpoints <a id="apiEndpoints"></a>

Swagger API docs can be found in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#apiDocs).

Smabbler API contains 4 endpoints in two groups:
  - _/analyze_
    - `/analyze/initialize` (POST) - used to initialize text analysis. Requires analyzed text and language model identifier as parameter. Returns a unique `OperationId` analysis identifier.
    - `/analyze/status` (POST) - returns status of text analysis. Requires `OperationId` identifier as parameter. Click [here](#analysisStatuses) to view possible statuses.
    - `/analyze/result` (POST) - returns result of text analysis (if available). Requires `OperationId` identifier as parameter.
  - _/algorithm_
    - `/algorithm/versions` (GET) - returns available pre-defined language models list

Base API url can be found in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#11-account--api-access-management-).

### 1.3. API key <a id="apiKey"></a>

Access to Smabbler API is granted by API Key. Each request must have an API key value set as `x-api-key` header value.

API key is assigned to Smabbler account and can be found in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#howToGetApiKey).

Please note that the API key is secret and must be treated appropriately to minimize the risk of leakage.
However, if you suspect that your API key has been compromised, you can roll your API key. Key roll will invalidate the current one and generate new key value. API Key roll can be done in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#howToRollApiKey).

By default, API key has an infinite lifetime. It can be disabled in two cases:

- if the key has been rolled
- if the account subscription has expired or ended

### 1.4. Analysis statuses <a id="analysisStatuses"></a>

There are 5 valid analysis statuses:

- `initialized` -> analysis was initialized
- `assigned`   -> analysis was assigned to processing node and waiting on being processed
- `processed`  -> analysis was processed and results waiting  
- `failed`     -> analysis failed due to reason mentioned in _message_ part of response
- `unknown`    -> status of analysis is unknown.

During normal operation, four (`initialized` | `assigned` | `processed` | `failed`) statuses are used to represent a state of analysis.

The `unknown` status is given only in case of most critical issues and usually requires contacting support.

### 1.5. Language models <a id="languageModels"></a>

The Smabbler API can be used to analyze text using a variety of language models, divided into two top-level groups:

- _pre-defined_ - ready to use language models prepared by Smabbler. List of currently available language models can be obtained from `/algorithm/versions` endpoint

- _custom_ - custom language models, tailored to specific needs. Can be built using [Q-lab](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide).

Language model used for analysis can be set during `/analyze/initialize` request under `algorithmVersion` field. Possible value depends on model type:

- for _pre-defined_ models - use model name returned from `/versions` endpoint
- for _custom_ model - use unique model ID, which can be copied from [Q-Lab Model list](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide#11-model-list-)

### 1.6. Limits and quotas <a id="limitsQuotas"></a>

There are following limits and quotas for API usage, depending on access (API key) type:

- for free early access:
  * max 10 requests per second
  * max 1 concurrent request
  * max 100000 requests per month
  * max analyzed text length (sent in `/analyze/initialize` request) - 4000 characters

- for paid regular access:
  * max 10 requests per second
  * max 1 concurrent request
  * max 100000 requests per month
  * max analyzed text length (sent in `/analyze/initialize` request) - 4000 characters

Learn more about free and regular access type [here](https://github.com/Smabbler/Docs/wiki/Account-&-Access#1-how-to-get-access-to-smabbler-).

### 1.7. API billing<a id="apiBilling"></a>

Currently API billing depends on API key (subscription type):

- for free early access - API usage is free
- for paid regular access - API usage costs as defined in [AWS Marketplace product](https://aws.amazon.com/marketplace/pp/prodview-slsrmfr7mpwuw).

Click [here](https://github.com/Smabbler/Docs/wiki/Account-&-Access#howToGetAccess) to learn more about Smabbler access types.

---

## 2. API typical use <a id="apiTypicalUse"></a>

In this section you will find typical API use example. We will analyze `Power is not passing.` text using `productnoise` model.

### 2.1. Prerequisites <a id="apiTypicalUsePrerequisites"></a>

To use API you will need:

- active API key (see more about API key [here](#apiKey)). Key value must be sent in every request in `x-api-key` header value.
- REST API / HTTP client. For example purposes we will use Swagger embedded in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#apiDocs) but you can use any other client like [Postman](https://www.postman.com/), [Insomnia](https://insomnia.rest/), [curl](https://curl.se/), etc.

### 2.2 Typical use example <a id="apiTypicalUseExample"></a>

For example purposes Swagger embedded in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#apiDocs) will be used as API client.

#### 2.2.1. Initialize analysis <a id="apiTypicalUseExampleInitialize"></a>

Each analysis in Smabbler API must start with `/analyze/initialize` POST request. This request will initialize analysis in Smabbler API system. 

There should be following parameters in JSON request body:

- `algorithmVersion` - language model identifier used to analyze (see more about language models [here](#languageModels)). For example purposes set value to `productnoise`
- `text` - text to analyze. For example purposes set value to `Power is not passing.`.

![obraz](https://github.com/Smabbler/Docs/assets/171017870/6e8b3483-9588-427c-bfdd-4c70a7b4027d)

Send request and wait for response:

![obraz](https://github.com/Smabbler/Docs/assets/171017870/937bbfdc-0d0f-416e-b973-d325eadc7ed7)

At this stage, analysis was initialized by Smabbler system. Request result contains `operationId` field which is a unique analysis identifier. This identifier is needed for analysis status checks and / or analysis results gathering.

### 2.2.2. Check analysis status <a id="apiTypicalUseExampleStatus"></a>

After initializing analysis you can check its status. You will need an `operationId` identifier from the previous step (`/analysis/initialize` request response).

To check analysis status send `/analyze/status` POST request with `operationId` identifier set in JSON body:

![obraz](https://github.com/Smabbler/Docs/assets/171017870/d52edcda-a9fb-44b8-abaf-d066fb1c4044)

Send request and wait for response:

![obraz](https://github.com/Smabbler/Docs/assets/171017870/8e575db4-4912-4882-a662-48a836426f37)

Observe `status` field in response (see [Analysis statuses docs](#analysisStatuses) for more about statuses). In our example analysis is in `processed` status and we can acquire results.

#### 2.2.3. Fetch analysis results <a id="apiTypicalUseExampleResults"></a>

If analysis has been completed and status is `processed` you can fetch analysis results. You will need an operationId identifier from the previous step (/analysis/initialize request response).

To fetch results send `/analyze/result` POST request with `operationId` identifier set in JSON body:

![obraz](https://github.com/Smabbler/Docs/assets/171017870/9e910786-0e4e-4559-82ab-f61e5603a850)

Send request and wait for response:

![obraz](https://github.com/Smabbler/Docs/assets/171017870/1a3efd33-4624-44ba-b0c1-7720b574c0f1)

Analysis results can be found in `result` field of JSON response body. Click [!here! docs needed](https://link.to/result/docs) to view results structure docs.