It is common for system/application designers, database administrators, programmers and developers in general to be creating file record layouts, structures, database tables and any form of temporary or permanent containers to contain data. One of the biggest problem in a large project is the amount of effort needed to standardize and enforce this standard across. Establishing guidelines and making it mandatory for new team members to strictly adhere to these guidelines is one of the ways to implement naming convention standards. Other ways include using products that apply the naming convention checking rules while you create the entities.

This tool uses an open concept, drawing upon the idea that the inspirational name might come from the raw information in the form of documents or text files written by requestors or users. At the point that the name is still in its descriptive form or non-existing yet. Using algorithms, tokenization and parsing techniques, to a certain extend, naming convention standards can be applied. For anything beyond, much more advanced technology will be needed and that is currently not within the consideration of this tool at this point this of writing. However, anything is possible as a technology enthusiast but, focus is needed to give roots to this budding notion of a tool.

This technique was conceived while working on a project and having to read 7 different documents which was maintained by 7 different individuals. The team members didn't have the time to group together and the project manager didn't prioritize naming convention standardization. After getting frustrated over all the different naming used both in English and Malay language. A predecessor to this tool in its very early form was created to scrape the 7 documents specifically so each time these documents get updated, their naming terms will be translated to a standardized naming. It was surprising to find out that less than 200 tokens exists. Subsequent introduction of new name elements were easily dealt with.

In summary, the steps can be categories into:
1. **Document**: Scrape the raw data from the document.
2. **Token Discovery**: Establish the tokenization rule and store the tokens into a mapping table.
3. **Token Standardization**: Edit the mapping table to enforce the naming standardization.
4. **Token Discovery**: Mapping table with the populated naming standards will be applied on the document.

# **The steps (docx):**
## Document
1. Go to "Document" on the menu.

2. Select a document.

![select document](https://user-images.githubusercontent.com/7022124/128820823-c1bfc0c6-b40d-4d47-87e5-5f7db54b91d7.png)

3. Select the language dictionary to store data that will be scraped from the document.

![select dictionary](https://user-images.githubusercontent.com/7022124/128821152-c12bf676-3177-4a93-8260-c3b50af97774.png)

4. Optionally if there was a older version document which was scraped before, that can be selected to apply the same settings if everything matches. This can be applied across other result sets as well and not just on the older document version.

5. Click on the "Scrape the selected document" to start the scraping.

6. Records with the following fields will appear:
* No: This is a running sequence number generated for each row read from the the document.
* Field Name: The entire row from the document will fit into this column.
* Status: Decide if the data will be used as part of the structure/layout/table. Put a tick if it is, otherwise leave it with a cross.
* Group: The name of the structure/layout/table that this field should be a part of.
The system will automatically list out all structure/layout/table that shares the same field name if it was previously save. In order to remove a field from the group, all records in that document need to be edited to contain the same group list (minus the unwanted group name) before saving.

![Document records](https://user-images.githubusercontent.com/7022124/128821279-4c576a75-0829-49a9-a1ee-2bcebd3dcee7.png)

7. Click on "Save"

8. To visualize the collected data, click on "Visualize".

![Entity Relationship](https://user-images.githubusercontent.com/7022124/128826647-f97a7fe6-2f36-4be9-9562-cf6fbced6222.png)
![Element Relationship](https://user-images.githubusercontent.com/7022124/128825017-c4647b43-eede-44fa-ad1d-4a34a41d1f15.png)

## Token Discovery
1. Select the dictionary language to work with.

![Select dictionary](https://user-images.githubusercontent.com/7022124/130884374-573a6d32-7aab-40e3-a65b-49c056dc51c3.png)

2. Click on "Load Dictionary List"

3. Select the documents to work by placing a tick on the "Select" column.

![Select document](https://user-images.githubusercontent.com/7022124/130884437-219decc8-37b3-4dcd-ac07-3b7885ddfadc.png)

4. Create the flow of rules.

![Create flow](https://user-images.githubusercontent.com/7022124/130884641-50a91177-b67c-4be9-bda9-6a1a6351e71f.png)

5. Create a task from a flow or sequence of flows.

![Create task](https://user-images.githubusercontent.com/7022124/130884683-da517706-c33a-462d-b8bc-9c2083a5ac29.png)

6. Click on "Apply Task".

![Element relationship](https://user-images.githubusercontent.com/7022124/130884892-d1632c4a-8672-46a4-9178-57a9485bb149.png)
![Data Transformation](https://user-images.githubusercontent.com/7022124/130884931-44cc7760-fab2-407c-bd46-86937466a00c.png)

## Token Standardization
1. Select the dictionary language to work with.

![select language](https://user-images.githubusercontent.com/7022124/130885799-a047ddfb-9630-47b8-9f8a-77444c77a46d.png)

2. Edit the map to enforce the naming standards.

![Token map](https://user-images.githubusercontent.com/7022124/130885732-edf25a14-b793-441b-b128-b09e729fd925.png)

3. Click on "Save" once completed.

## Token Discovery
Repeat this step and the standardization map will be applied.

Example of **joining by underscore**

![Join by underscore](https://user-images.githubusercontent.com/7022124/130886260-da98ed6c-3fdd-4cd1-932d-d245a2da4558.png)
![Join by underscore ER](https://user-images.githubusercontent.com/7022124/130886332-511b5290-3641-4d7b-b790-4c68e8e6fea2.png)
![Join by underscore DT](https://user-images.githubusercontent.com/7022124/130886381-bface054-57a4-4df5-bf8d-e9d5bcc02f14.png)

Example of **camel case**

![Camel case](https://user-images.githubusercontent.com/7022124/130886425-03058bb8-4e22-4cdb-8311-2d959e6d9615.png)
![Camel case ER](https://user-images.githubusercontent.com/7022124/130886477-a9ef44e8-c560-4196-afe9-5a4172aec443.png)
![Camel case DT](https://user-images.githubusercontent.com/7022124/130886517-1cd4768e-5fbc-4c7e-8d18-196de41a09d1.png)





