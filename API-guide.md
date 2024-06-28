# Smabbler API

Smabbler API is internet facing REST API allowing to analyze text using Smabbler language models.

---

## Table of contents

- [1. API Overview](#apiOverview)
  * [1.1. API fundamentals](#apiOverview)
  * [1.2. API endpoints](#apiEndpoints)
  * [1.3. API key](#apiKey)
  * [1.4. Analysis statuses](#analysisStatuses)
  * [1.5. Language models](#languageModels)
  * [1.6. Limits and quotas](#limitsQuotas)
---

## 1. API Overview <a id="apiOverview"></a>

### 1.1. API fundamentals <a id="apiFundamentals"></a>

- Each text analysis in Smabbler API is separate unit, which is identified by uniqe `OperationId`. Currently, API supports only single text analysis per operation / request

- Text analysis using Smabbler API can be done in asynchronous way, by sending separate REST requests for initializing analysis, and separate for results acquiring

- Access to API is granted by API key, which is assigned to Smabbler Portal Account. More details can be found in [API key](#apiKey) section

- Analysis can be done using one of pre-defined language models ([!link to models desc needed!](https://link.to/models)) or custom model built using Q-Lab ([See more info about Q-Lab](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide))

- There are some API limits and quotas, which can be reviewed [here](#limitsQuotas)

### 1.2. API endpoints <a id="apiEndpoints"></a>

Swagger API docs can be found in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#apiDocs).

Smabbler API contains 4 endpoints in two groups:
  - _/analyze_
    - `/analyze/initialize` (POST) - used to initialize text analysis. Requires analyzed text and language model identifier as parameter. Returns unique `OperationId` analysis identifier.
    - `/analyze/status` (POST) - returns status of text analysis. Requires `OperationId` identifier as parameter. Click [here](#analysisStatuses) to view possible statuses.
    - `/analyze/result` (POST) - returns result of text analysis (if available). Requires `OperationId` identifier as parameter.
  - _/algorithm_
    - `/algorithm/versions` (GET) - returns available pre-defined language models list

Base API url can be found in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#11-account--api-access-management-).

### 1.3. API key <a id="apiKey"></a>

Access to Smabbler API is granted by API Key. Each request must have api key value set as `x-api-key` header value.

API key is assigned to Smabbler account and can be found in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#howToGetApiKey).

Please note that the API key is secret and must be treated appropriately to minimize the risk of leakage.
However, if you suspect that your API key has been compromised, you can roll your API key. Key roll will invalidate current one and generate new key value. API Key roll can be done in [Smabbler Portal](https://github.com/Smabbler/Docs/wiki/Portal-Guide#howToRollApiKey).

By default, key has infinity lifetime. API key can be disabled in two cases:

- if key has been rolled
- if account subscription was expired or ended

### 1.4. Analysis statuses <a id="analysisStatuses"></a>

There are 5 valid analysis statuses:

- `initialized` -> analysis was initialized
- `assigned`   -> analysis was assigned to processing node and waiting on being processed
- `processed`  -> analysis was processed and results waiting  
- `failed`     -> analysis failed due to reason mentioned in _message_ part of response
- `unknown`    -> status of analysis is unknown.

During normal operation, four (`initialized` | `assigned` | `processed` | `failed`) statuses are used to represent state of analysis.

The `unknown` status is given only in case of most critical issues and usually requires contacting support.

### 1.5. Language models <a id="languageModels"></a>

The Smabbler API can be used to analyze text using a variety of language models, divided into two top-level groups:

- _pre-defined_ - ready to use language models prepared by Smabbler. List of currently available language models can be obtained from `/algorithm/versions` endpoint

- _custom_ - custom language models, tailored to specific needs. Can be built using [Q-lab](https://github.com/Smabbler/Docs/wiki/Q%E2%80%90Lab-Guide).

Language model used for analysis can be set during `/analyze/initialize` request under `algorithmVersion` field. Possible value depends on model type:

- for _pre-defined_ model - use model name returned from `/versions` endpoint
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

---

## 2. How To?

### 2.1. Assumptions

- That tool of choice used to send requests to API is already configured and in place.
- Whole use-case will be made using Postman, with Postman collection version of API definition.
- Important note: Starting from version 10.14, Postman has begun the process of discontinuing support for collections for Scratch Pad mode, that is, for not logged-in (offline) users.
For new installations, Scratch Pad will no longer be available, and for existing ones, it will be deprecated on August 16, 2023. To continue using collections, it will be necessary to use Postman in logged-in (online) mode.
If for any reason this is not an acceptable scenario for you, you may use another API client, such as Insomnia - all described steps will be analogous.

### 2.2. Initial steps

- Any tool to handle http requests
- Ensure that you received:
  - `Username`
  - `Password`
  - `API Key`
  - `API definition`

### 2.3. API Key

- Each user should have its own, dedicated API Key, which will be used to enable usage of API, and enforce limits, according to given Usage Plan.
- At its form, API Key is a alphanumeric, user unique string.
- Each request should contain header `x-api-key` with given key.

![xapikey](https://github.com/Smabbler/Docs/assets/171017870/a9d61084-d024-49b9-ba9d-f2ef5be913ac)

**Important note**: _For the purpose of this guide, the presented examples show where to input the required values directly, at the point of use.
However, in reality, for sensitive information, it is recommended to use the Variables mechanism and set the respective values as Secret, and then utilize these variables in the appropriate places.
Values such as the ApiKey, for instance, should be protected in this manner._

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/f3904d72-c99d-43ba-b3c4-2adf585115fb)
![image](https://github.com/Smabbler/PortalDocs/assets/171017870/91d6ea6f-5c4a-4427-bf7a-fc4d2cdfd419)

### 2.4. Steps

#### 2.4.1. Prepare to handle given requests (requests body are visible in smabbler api tab):

```
  - /analyze
    - /analyze/initialize (POST)
    - /analyze/status     (POST)
    - /analyze/result     (POST)
  - /algorithm
    - /algorithm/versions (GET)
```

#### 2.4.2. Initialize analysis by sending request to `/analyze/initialize` with:

- Valid `algorithmVersion` (which could be obtained from `/algorithm/versions` endpoint) 
- And `text` which is what you would like to analyze
- Example request body:
```
{
  "algorithmVersion": "devices",
  "text": "Dear [Name of Customer Support Representative], I am writing this email to express my disappointment and frustration with the AGD equipment that I recently purchased from your company."
}
```
- As a response, json with `operationId` will be given, in a form of:
```
{
    "operationId": "987654aa-123b-44dd-c567-1234567890"
}
```
- Save it for future processing

#### 2.4.3. (Optional) Fetch status of analysis by sending `/analyze/initialize` result to `/analyze/status` endpoint

- Example request body:
```
{
    "operationId": "987654aa-123b-44dd-c567-1234567890"
}
```

- Typical response looks like follows:
```
{
    "operationId": "987654aa-123b-44dd-c567-1234567890",
    "status": "processed",
    "message": "Analyze was processed and results are waiting on fetch by limited period of time"
}
```

#### 2.4.4. Fetch result and associated status of analysis by sending `/analyze/initialize` result to `/analyze/result` endpoint
- Example request body:
```
{
    "operationId": "987654aa-123b-44dd-c567-1234567890",
    "status": "processed",
    "message": "Analyze result is ready and could be found under 'result'",
    "result": {
        "Id": "1688457241607",
        "Items": [
            {
                "IsEmpty": false,
                "Group": "cr",
                "Field": "cr",
                "OriginId": "S_0",
                "Text": "Water pump failed due to blown capacitor. Capacitor was replaced and unit restarted to then find pump bearings heavily worn.",
                "PartText": "-",
                "Model": "@topic",
                "Category": "#replacement",
                "Result": "*invalid item replacement",
                "Object": "capacitor",
                "MatchA": "capacitor",
                "CategoryMatchA": null,
                "BaseMatchA": "capacitor",
                "AttributeValueA": null,
                "MatchB": "replacement",
                "CategoryMatchB": "-",
                "BaseMatchB": "replacement",
                "AttributeValueB": "-",
                "Cells": [...]
            },        
            {
                "IsEmpty": false,
                "Group": "cr",
                "Field": "cr",
                "OriginId": "S_0",
                "Text": "Water pump failed due to blown capacitor. Capacitor was replaced and unit restarted to then find pump bearings heavily worn.",
                "PartText": "-",
                "Model": "@product issue",
                "Category": "#burst / burned out",
                "Result": "blown capacitor",
                "Object": "capacitor",
                "MatchA": "capacitor",
                "CategoryMatchA": null,
                "BaseMatchA": "capacitor",
                "AttributeValueA": null,
                "MatchB": ".blow",
                "CategoryMatchB": "-",
                "BaseMatchB": "blown",
                "AttributeValueB": "-",
                "Cells": [...]
            },
            {
                "IsEmpty": false,
                "Group": "cr",
                "Field": "cr",
                "OriginId": "S_0",
                "Text": "Water pump failed due to blown capacitor. Capacitor was replaced and unit restarted to then find pump bearings heavily worn.",
                "PartText": "-",
                "Model": "@product issue",
                "Category": "#mechanical failure",
                "Result": ".deterioration",
                "Object": "pump bearing",
                "MatchA": "bearing",
                "CategoryMatchA": null,
                "BaseMatchA": "pump bearings",
                "AttributeValueA": null,
                "MatchB": ".deterioration",
                "CategoryMatchB": "-",
                "BaseMatchB": "worn",
                "AttributeValueB": "-",
                "Cells": [...]
            },
            {
                "IsEmpty": false,
                "Group": "cr",
                "Field": "cr",
                "OriginId": "S_0",
                "Text": "Water pump failed due to blown capacitor. Capacitor was replaced and unit restarted to then find pump bearings heavily worn.",
                "PartText": "-",
                "Model": "@devices",
                "Category": "#pumps",
                "Result": "water pump",
                "Object": "water pump",
                "MatchA": "water pump",
                "CategoryMatchA": null,
                "BaseMatchA": "water pump",
                "AttributeValueA": null,
                "MatchB": "-",
                "CategoryMatchB": "-",
                "BaseMatchB": "-",
                "AttributeValueB": "-",
                "Cells": [...]
            },
            {
                "IsEmpty": false,
                "Group": "cr",
                "Field": "cr",
                "OriginId": "S_0",
                "Text": "Water pump failed due to blown capacitor. Capacitor was replaced and unit restarted to then find pump bearings heavily worn.",
                "PartText": "-",
                "Model": "@devices",
                "Category": "#condenser",
                "Result": "capacitor",
                "Object": "capacitor",
                "MatchA": "capacitor",
                "CategoryMatchA": null,
                "BaseMatchA": "capacitor",
                "AttributeValueA": null,
                "MatchB": "-",
                "CategoryMatchB": "-",
                "BaseMatchB": "-",
                "AttributeValueB": "-",
                "Cells": [...]
            },
            ...
        ],
    ...
    }
}
```