## 1. QueryLab

QueryLab is a powerful tool for creating custom language models for text labeling and classification in just a few simple steps.

### 1.1. Model List <a id="modelList"></a>

In this section, you will find a list of your private models, each with one of three statuses:

- *Active*: The model is currently being used in analysis.
- *Inactive*: The model is generated and ready to be used.
- *Draft*: The model is not yet generated.

Each text model is identified by a unique `ID` field, which can be used for Smabbler API needs.

![obraz](https://github.com/Smabbler/Docs/assets/171017870/a7b18179-bab5-448a-a086-8d850b9956de)


### 1.2. Creating a New Text Model

To create a new text model:

1. Click the `Create New Model` button.
2. The draft version of your model will be created automatically with a name consisting of the date and time of draft creation.
3. There are two scenarios for model building:
   - `without file scenario`: Build your model from scratch. This option is already selected at the start.
   - `file scenario`: Use data from a CSV file to build your queries and models.

You can switch between scenarios at any time by clicking the gray button on the top left. However, please note that your progress will not be saved unless you generate your model.

![selected scenario](https://github.com/user-attachments/assets/a3cd9f38-33ce-4f03-a8a1-097b283c26b9)

#### 1.2.1. Without file model building

In this section, you can create your query using words, phrases, or predefined clusters.

- Configure your query by providing a **Topic / label** (concept) in the text field.

It can be a single word, topic, phrase, or value that your text model has to extract. For example, you can use a sentence like *"red car has engine problem"*, a short phrase like *"drugs availability"* or a single word like *"emotions"*.

- Click the **Add context** button, if you want to add information that specifies the concept.

![car problems](https://github.com/user-attachments/assets/3e60671f-4b6d-4ee6-8422-a0e9118bb92d)

You can build concepts using words written together (e.g., query *"car problem"* will identify all car-related problems) or separately (e.g., *"car"* + *"problem"*) to identify information related to cars and/or problems.

#### 1.2.2. Expanding Your Query

You can use clusters to expand your query:

- Click on the vial icon to search for aggregated concepts associated with the word you entered. There are two search options:
  - `Contains`: Filters words that contain the word you entered, e.g., highlights words like *"card"* or *"care"* for the word *"car".*
  - `Whole Word`: Filters words that match the whole word, e.g., highlights words like *"car"* or *"car seat"* for the word *"car"*.

Predefined clusters are available in various topical domains. Double-click to add them to your topic / label or context section.

#### 1.2.3. Building Your Query

To build a query, there are two options:

- `SYNONYMS`: Get a query for concepts with the same meaning (synonymous).

![drugs availability narrow](https://github.com/user-attachments/assets/2ba0cceb-a670-4316-971e-e990487c944a)

- `SIMILARS`: Extend your queries with similar terms but in a much wider context.

You can configure and build as many queries as you want.

### 1.3. Annotating text

For the entered text, select the desired annotation type to identify specific linguistic elements:

- `All`: Annotates all phrases.
- `Noun Phrase`: Labels noun phrases, which include a noun and its modifiers.

![noun phrase2](https://github.com/user-attachments/assets/1f40a11f-52a3-4ebb-8b55-038d0d2b8e2e)

- `Verb Phrase`: Labels verb phrases, which consist of a verb and any object or modifier directly related to it.

![verb phrase](https://github.com/user-attachments/assets/d76ea8c0-ea94-4511-b1ca-ddb8397c6780)

- `Descriptive Phrase`: Labels descriptive phrases that provide additional information about a noun or a verb.

![descriptive phrase](https://github.com/user-attachments/assets/d2d14191-d1cc-4489-a8ba-64ec079b3a7e)

### 1.4. Queries preview and model generation

In the `MY QUERIES` section, you can review your built queries, preview matched clusters' content, and modify them by removing words/groups from the base and context fields.

To generate your text model, select the query(ies) you want to use and click the `GENERATE YOUR MODEL` button. You will be redirected to the list of your private text models, where you can activate your model for use in analysis.

### 1.5. Model activation

If there is already an active model, click the toggle button of the model you want to activate and confirm in the pop-up window that you want to deactivate the currently active model and activate the chosen one. Your models will have a `pending activation` or a `pending inactivation` status during this process.

Once the activation process is complete, you can use the `Try Model in Analysis` button. This will redirect you to the analysis tab, where your custom language model will already be selected and ready for analysis.

---