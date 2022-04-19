### Requirements
* Grab a pen and pencil. You may (absolutely should) want to jot down notes as you read the requirements.
* There are many calculations and metrics for measuring and reporting churn rate. In the upcoming scenario and challenges, churn rate will be calculated as current quarter cancellations divided by current quarter subscribers.
* Carefully follow the naming conventions as specified in the scenario for query names, field names, and projection names since they're used to validate the challenges.
     * As you create queries or add widgets to the dashboard used in the challenges, make sure to update the query name to the name specified in the challenge as they are required for validation.
     * Use camel case spelling for variables and projection names, that is, lastName.
     * Use proper case for field names, that is, Last Name.
     * Use the underscore ( _ ) for API queries, fields and datasets containing spaces, that is, Last_Name.
* For validation purposes it's recommended that you don't add comments or notes to your queries or triggers.
* Create an Tableau CRM Developer Edition (DE) org for this challenge. This environment is enabled with Tableau CRM and Einstein Discovery. (Note: the default apps will not be used in this challenge).
* Install the unmanaged package to implement the Subscriber object. Note: the unmanaged package won't create a tab for the custom object, so it's recommended that you implement these steps to create a tab for it on your org. If you have trouble installing a managed or unmanaged package or app from AppExchange, follow the steps in this article.
* Download and unzip the data-insight-specialist.zip and save it to your desktop.
* The CSV files contain US formatted date fields. If your org's locale is not en-US, you may want to consider changing it by following these steps or changing the formats of the Subscription Date and Churn Date fields based on your org's location.

### References
* Use the Analytics SAQL Reference Guide to help you with SAQL query structure and syntax.
* The Tableau CRM Learning Adventure app contains examples that may be helpful with the challenges. Your DE is already equipped with the app. In Analytics Studio, click Create | App | Start from Template | Create App from Template | Learning Adventure.
* The Let's Play Salesforce YouTube channel also has helpful videos with plenty of SAQL and binding examples to reference.

### Importing Data
You will be asked to perform multiple upload processes for the challenges. It's suggested for superbadge validation to follow the steps outlined below. You may opt to use a dataflow to upload data into Tableau CRM but not data sync (replication). Data Sync adds a suffix to dataset field names which the superbadge won't be able to validate.

### Import records into the Subscriber object.
1. In Setup, enter Data Import Wizard in the Quick Find box and select Data Import Wizard.
2. Click Launch Wizard.
3. Click Custom objects then select Subscribers.
4. Click Add New Records. Select --None-- for the choices in the drop-down menus.
5. Click CSV. Select Choose File and navigate to Beattie Subs.csv on your desktop. Click Next.
6. Click Next, then Start Import.
7. Click Ok.

### Assign the Tableau CRM Plus Admin permission to your user ID.
1. In Setup, enter Permission Sets in the Quick Find box and select Permission Sets.
2. Click the Tableau CRM Plus Admin permission.
3. Click the Manage Assignments button then click the Add Assignments button.
4. Locate your name among the list of users and place a checkmark next to it.
5. Click the Assign button then Done.

### Individually upload the Beattie Subs.csv and Beattie OEM Survey.csv files.
1. In Analytics Studio, create a new blank app named Beattie for your work. (Note: if the Create button is not visible, go to the Assign the Tableau CRM Plus Admin permission to your user ID section.)
2. Locate and click the Create button and select Dataset.
3. Click CSV File on the following page.
4. Click the Select a file or drag it here button and navigate to your file in the folder of your desktop.
5. Click Next.
6. In the App field, replace the current app and select the Beattie app.
7. Click Next.
8. Keep the default metadata settings.
9. Click the Upload File button on the bottom right.
10. Click Close.

### Upload the Beattie Dashboard.json file.
1. Open the JSON file in a text editor and copy it.
2. In the Analytics Studio Home page, click Create | Dashboard | Create Blank Dashboard.
3. Open the JSON Editor. Hold down Ctrl+E for a PC, or Cmd+E for a Mac.
4. Replace the existing dashboard JSON by selecting the existing JSON code and deleting it.
5. Click line 1 in the JSON Editor and paste the copied JSON code.
6. Click Done when complete.
7. Save the dashboard template into the Beattie app.
8. Click X on each open tab to return to the Analytics Studio Home page.