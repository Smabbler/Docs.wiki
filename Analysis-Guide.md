In the `Analysis` section, you can analyze your own text (up to 4000 characters), choose a random quote, or upload a CSV file containing your dataset.

---

## Contents

- [1. Text path analysis](#textPathAnalysis)
  * [1.1. Text path analysis results](#textPathAnalysisResults)
- [2. CSV file analysis](#csvFileAnalysis)
  * [2.1. CSV file analysis results](#csvFileAnalysisResults)
  * [2.2. Supported CSV standards](#csvSupportedStandards)


---


## 1. Text path analysis <a id="textPathAnalysis"></a>

If you choose the `Text` path:

* First, select a predefined topical model or your own text model (if activated). Clicking on a predefined model will display more information about it underneath.
* Next, insert your own text in the text field area or choose from ready-made example sentences. Once the analysis is finished, you will see a results page with five tabs.

![text path analysis example](https://github.com/user-attachments/assets/66c1cd2c-522b-401d-b391-049006379612)

### 1.1. Text path analysis results <a id="textPathAnalysisResults"></a>

_TIP: In the text preview window seen on the first four tabs, you can hover over a word to see a small tooltip with the word's unified base and type!_

- `CLASSIFICATION`
  - In the table, you'll find the model used for processing your sentence, the category, and the result recognized by the applied model. The "Match A and B" section provides an explanation of the result.

![classification result](https://github.com/user-attachments/assets/1f240b0c-7fc1-453b-bbb6-123b31acb639)


- `CLAUSES`
  - Here, your sentence(s) are broken down into smaller parts called clauses.

![clauses](https://github.com/user-attachments/assets/45677cb9-66e9-48cb-be6f-ca2cd76ae01c)


- `PHRASES`
  - Here, your sentence(s) are broken down into their constituent parts and classified into various grammatical phrases to help you understand their structure and relationships within the sentences.

![phrases](https://github.com/user-attachments/assets/e79f7285-d1d5-49ae-935c-ef8c0e89efe3)


- `GRAMMAR`
  - Here, the grammatical structures of your sentence(s) are identified. Each relationship describes how one word or phrase is connected to another in terms of grammatical structure and semantic meaning. This tab divides phrases into verb and noun phrases and assigns roles to each word or phrase.
  Underneath the field with your text, you can find the detected language.

![grammar noun](https://github.com/user-attachments/assets/d6d7c6b0-09ae-451b-9e5f-33788d92af20)

![grammar verb](https://github.com/user-attachments/assets/71ca4c83-6865-42a6-88f9-b0b6effed798)

- `JSON`
  - Here, you can find a structured, machine-readable output of the entire text analysis in JSON format.

![JSON](https://github.com/user-attachments/assets/7ad0cb95-cf26-425d-bc6c-f260315c5d25)

---

## 2. CSV file analysis <a id="csvFileAnalysis"></a>

If you choose the `CSV file` path:

1. Upload your CSV file containing the dataset. Ensure that your file complies with the [supported standards](https://github.com/Smabbler/Docs/wiki/Analysis-Guide/_edit#22-supported-csv-standards-). You can upload it by dragging the file to the drop area or click on the `BROWSE...` button and select a file. Remember that in this version, you'll see results for the first 100 records.

![csv file path](https://github.com/user-attachments/assets/759520d6-0c8b-4e28-b817-ca985bdcabdb)

As your file is imported successfully, on the right bottom you will see a notification:

![success notification](https://github.com/user-attachments/assets/5a216341-a918-4f3f-ab86-e4331fa823f8)


2. As your file is uploaded, select a column with a unique ID (step 1) and a column with text for analysis (step 2). If you need to review the original file, use the `Preview CSV` tab above. In Step 3, you can choose any columns from the original file that you wish to include in the results file. Then, click on the `Load` button.

![csv file steps](https://github.com/user-attachments/assets/16a323a1-18ed-4aca-83d0-51c5643edd94)

3. Next, select a predefined topical model or your own text model (if activated) and click the `Analyze` button to start.

![csv final step](https://github.com/user-attachments/assets/de0f2d33-fcf2-401c-a6bd-d8c073148050)

As the analysis is processing, you will see a progress screen displaying the number of successfully analyzed texts, failed analyses, and timeouts. If you click on the `Cancel` button during the process, you will see the results for the texts that have been analyzed until that time.

![progress](https://github.com/user-attachments/assets/976acadc-32ff-451c-adbc-9a7ad7f9799c)

### 2.1. CSV file analysis results <a id="csvFileAnalysisResults"></a>

Once the analysis process is finished, you will see three buttons:

- `Raw Data`
  - It shows how your text is decomposed into its grammatical components and the relationships between different parts of it. It provides a clear and structured view of the raw data, facilitating deeper analysis and insight into the linguistic features of your text.

![raw results](https://github.com/user-attachments/assets/1612ff30-d3b1-4519-af80-f3d232ed7074)


- `Results`
  - It shows your data processed and analyzed. You can find text features as an output of the activated model processing. At the top of the window, there are options to export the results in either CSV or JSON format, allowing for further analysis and data usage outside of the Smabbler Portal. It provides the high-level outcomes of your text analysis, showing how each record in your dataset has been processed and classified according to the selected model.

![results](https://github.com/user-attachments/assets/3b234b01-5fd8-4ab2-9d40-59cf7a3edb3d)

- `Visualizations`
  - Here you can view your classified data in pie and bar chart formats.

### 2.2. Supported CSV standards <a id="csvSupportedStandards"></a>

To ensure compatibility and successful analysis, your CSV files must adhere to the following standards:

-   **Delimiter**: Semicolon (`;`)
-   **Encoding**: UTF-8
-   **Maximum file size**: 10 MB