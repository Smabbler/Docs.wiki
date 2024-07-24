QueryLab is a powerful tool for creating custom language models for text labeling and classification in just a few simple steps.

---

## Contents

-   [1. Model list](#modelList)
-   [2. Creating a new text model](#newModelCreation)
    -   [2.1. Without file model building](#withoutFileModel)
        -   [2.1.1. Expanding your query](#queryExpansion)
        -   [2.1.2. Building your query](#queryBuilding)
    -   [2.2. Annotating text](#textAnnotation)
    -   [2.3. With file model building](#fileModelBuilding)
    -   [2.4. Queries preview and model generation](#queryPreviewAndGeneration)
-   [3. Model activation](#modelActivation)
---


## 1. Model list <a id="modelList"></a>

In this section, you will find a list of your private models, each with one of three statuses:

- *Active*: The model is currently being used in analysis.
- *Inactive*: The model is generated and ready to be used.
- *Draft*: The model is not yet generated.

Each text model is identified by a unique `ID` field, which can be used for Smabbler API needs.

![obraz](https://github.com/Smabbler/Docs/assets/171017870/a7b18179-bab5-448a-a086-8d850b9956de)

---

## 2. Creating a new text model <a id="newModelCreation"></a>

To create a new text model:

1. Click the `Create New Model` button.
2. The draft version of your model will be created automatically with a name consisting of the date and time of draft creation.
3. There are two scenarios for model building:
   - `without file scenario`: Build your model from scratch. This option is already selected at the start.
   - `file scenario`: Use data from a CSV file to build your queries and models.

You can switch between scenarios at any time by clicking the gray button on the top left. However, please note that your progress will not be saved unless you generate your model.

![selected scenario](https://github.com/user-attachments/assets/a3cd9f38-33ce-4f03-a8a1-097b283c26b9)

### 2.1. Without file model building <a id="withoutFileModel"></a>

In this section, you can create your query using words, phrases, or predefined clusters.

- Configure your query by providing a **Topic / label** (concept) in the text field.

It can be a single word, topic, phrase, or value that your text model has to extract. For example, you can use a sentence like *"red car has engine problem"*, a short phrase like *"drugs availability"* or a single word like *"emotions"*.

- Click the **Add context** button, if you want to add information that specifies the concept.

![car problems](https://github.com/user-attachments/assets/3e60671f-4b6d-4ee6-8422-a0e9118bb92d)

You can build concepts using words written together (e.g., query *"car problem"* will identify all car-related problems) or separately (e.g., *"car"* + *"problem"*) to identify information related to cars and/or problems.

#### 2.1.1. Expanding your query <a id="queryExpansion"></a>

You can use clusters to expand your query:

- Click on the vial icon to search for aggregated concepts associated with the word you entered. There are two search options:
  - `Contains`: Filters words that contain the word you entered, e.g., highlights words like *"card"* or *"care"* for the word *"car".*
  - `Whole Word`: Filters words that match the whole word, e.g., highlights words like *"car"* or *"car seat"* for the word *"car"*.

Predefined clusters are available in various topical domains. Double-click to add them to your topic / label or context section.

#### 2.1.2. Building your query <a id="queryBuilding"></a>

To build a query, there are two options:

- `SYNONYMS`: Get a query for concepts with the same meaning (synonymous).

![synonyms](https://github.com/user-attachments/assets/a61333da-7b85-486c-ab4e-0fbb22f2c9fe)


- `SIMILARS`: Extend your queries with similar terms but in a much wider context.

You can configure and build as many queries as you want.

### 2.2. Annotating text <a id="textAnnotation"></a>

For the entered text, select the desired annotation type to identify specific linguistic elements.

![annotation](https://github.com/user-attachments/assets/d50fde7e-c859-431c-9d33-ff03972bcaa9)

example sentence: _The little girl wandered through the beautiful garden, pausing occasionally to smell the fragrant flowers._

- `All`: Annotates all phrases.

![annotate all](https://github.com/user-attachments/assets/993407a0-9d43-4239-b492-31e2a729477a)

- `Noun Phrase`: Labels noun phrases, which include a noun and its modifiers.

![noun phrases](https://github.com/user-attachments/assets/b78dabe3-fa24-4117-b510-b18de99a5227)

- `Verb Phrase`: Labels verb phrases, which consist of a verb and any object or modifier directly related to it.

![verb phrases](https://github.com/user-attachments/assets/9706e7fe-3d49-4150-8b1a-83b573a267aa)

- `Descriptive Phrase`: Labels descriptive phrases that provide additional information about a noun or a verb.

![descriptive phrases](https://github.com/user-attachments/assets/4506f0b8-8e43-4c7a-b21f-f347e3ebe84b)

### 2.3. With file model building <a id="fileModelBuilding"></a>

### 2.4. Queries preview and model generation <a id="queryPreviewAndGeneration"></a>

In the `MY QUERIES` section, you can review your built queries, preview matched clusters' content, and modify them by removing words/groups from the base and context fields.

To generate your text model, select the query(ies) you want to use and click the `GENERATE YOUR MODEL` button. You will be redirected to the list of your private text models, where you can activate your model for use in analysis.

---

## 3. Model activation <a id="modelActivation"></a>

If there is already an active model, click the toggle button of the model you want to activate and confirm in the pop-up window that you want to deactivate the currently active model and activate the chosen one. Your models will have a `pending activation` or a `pending inactivation` status during this process.

Once the activation process is complete, you can use the `Try Model in Analysis` button. This will redirect you to the analysis tab, where your custom language model will already be selected and ready for analysis.

---