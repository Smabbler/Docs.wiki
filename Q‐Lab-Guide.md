## 1. QueryLab

QueryLab is a powerful tool for creating custom language models for text labeling and classification in just a few simple steps.

### 1.1. Model List <a id="modelList"></a>

In this section, you will find a list of your private models, each with one of three statuses:

- *Active*: The model is currently being used in analysis.
- *Inactive*: The model is generated and ready to be used.
- *Draft*: The model is not yet generated.

Each language model is identified by unique `ID` field, which can be used for Smabbler API needs.

![obraz](https://github.com/Smabbler/Docs/assets/171017870/a7b18179-bab5-448a-a086-8d850b9956de)


### 1.2. Creating a New Text Model

To create a new text model:

1. Click the `Create New Model` button.
2. In the pop-up window, enter a name for your model.
3. Select a scenario for your model:
   - `I have a file (file-based)`: Use data from a CSV file to build your queries and models.
   - `I don’t have a file (freestyle)`: Build your model from scratch.

#### 1.2.1. Freestyle model building

In the Freestyle section, you can create your query using words, phrases, or predefined clusters.

- Configure your query by providing a **base phrase** (concept) in the text field.

It can be a single word, topic, phrase, or value that your text model has to extract. For example, you can use a sentence like *"red car has engine problem"*, a short phrase like *"car problem"* or a single word like *"overheating"*.

- In the **context phrase** field, you can add information that specifies the concept.

You can build concepts using words written together (e.g., query *"car problem"* will identify all car-related problems) or separately (e.g., *"car"* + *"problem"*) to identify information related to cars and/or problems.

#### 1.2.2. Expanding Your Query

You can use clusters to expand your query:

- Click on the vial icon to search for aggregated concepts associated with the word you entered. There are two search options:
  - `Contains`: Filters words that contain the word you entered, e.g., highlights words like *"card"* or *"care"* for the word *"car".*
  - `Whole Word`: Filters words that match the whole word, e.g., highlights words like *"car"* or *"car seat"* for the word *"car"*.

Predefined clusters are available in various topical domains. Double-click to add them to your base or context section.

#### 1.2.3. Building Your Query

To build a query, there are two options:

- `BUILD NARROW`: Get a query for concepts with the same meaning (synonymous).
- `BUILD EXTENDED`: Extend your queries with similar terms but in a much wider context.

You can configure and build as many queries as you want. Remember that each of them must have a unique query name.

### 1.3. Annotating text

For the entered text, select the desired annotation type to identify specific linguistic elements:

- `All`: Annotates all phrases.
- `Noun Phrase`: Labels noun phrases, which include a noun and its modifiers.
- `Verb Phrase`: Labels verb phrases, which consist of a verb and any object or modifier directly related to it.
- `Descriptive Phrase`: Labels descriptive phrases that provide additional information about a noun or a verb.

### 1.4. Queries preview and model generation

In the `MY QUERIES` section, you can review your built queries, preview matched clusters' content, and modify them by removing words/groups from the base and context fields.

To generate your text model, select the query(ies) you want to use and click the `GENERATE YOUR MODEL` button. You will be redirected to the list of your private text models, where you can activate your model for use in analysis.

### 1.5. Model activation

If there is already an active model, click the toggle button of the model you want to activate and confirm in the pop-up window that you want to deactivate the currently active model and activate the chosen one. Your models will have a `pending activation` or a `pending inactivation` status during this process.

Once the activation process is complete, you can use the `Try Model in Analysis` button. This will redirect you to the analysis tab, where your custom language model will already be selected and ready for analysis.