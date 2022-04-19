Accurately calculating subscriber churn is going to be critical to Beattie Media’s plans to go public. Cancellation rates for their streaming services have been high because some subscribers only sign up for their favorite programs, such as Keeping Up with the Real Housewives In Paradise, The Walking Handmaids, or their favorite sporting event.

To help them safeguard their revenue and profits, Arnas and Olivia are asking for a chart that can help them get a better understanding of Beattie Media’s churn rate from quarter to quarter.

Open the Beattie Media dashboard and put it in Edit mode.

Locate the dashboard section labeled CHALLENGE 1 and replace it with a chart widget.

Use the Beattie Subs dataset.

Add Churn Rate as the query name.

Create a Churn Rate field which shows the percentage of subscribers who cancelled their service in a quarter. Beattie Media’s definition of churn is:

Beattie Media’s churn rate equation, where Churn Rate equals Current Quarter Cancellations (indicated by the ChurnDate field) divided by Current Quarter Subscribers (which is new quarter subscribers plus previous quarter subscribers minus previous quarter cancellations)

Churn Rate needs the data to be organized by quarterly subscriber activity (sign ups and cancellations). For example, using a projection such as, ActivityDate_Year and ActivityDate_Quarter can be used to group data by Subscription Date and Churn Date.
There are some quarters in the Beattie Subs file with only one type of activity, for example, no service sign ups, just cancellations. Keep this in mind as you group, cogroup, or union your data streams.
The calculation you're asked to create in this challange is tough, but Arnas and Olivia have confidence in you! Use the table in the above Churn Rate graphic to help you devise your formula for this challenge.
Present your solution as a Line chart.

Add a chart marker to the first quarter on your chart that's reporting a churn rate. It will be a hard-coded marker to help validation assess your solution.

Save your dashboard as Beattie Media Executive Dashboard in the Beattie app.

Your solution should follow this example.

A Subscriber Churn chart showing the time period between Q1 2016 and Q4 2018, with churn rate peaking at close to 30 percent in Q3 2016.

Display Churn by Tenure
Beattie Media’s wheeling and dealing to make their newer subscribers happy has also come at a cost to their loyal subscribers, who were there at the beginning. Arnas and Olivia are dismayed to hear their longtime subscribers are feeling ignored and starting to lose their sense of loyalty. These once-steadfast subscribers are also cancelling their services for better deals. Arnas and Olivia would like to monitor churn within subscriber tenure. For example, measure the number of subscribers who’ve been with them for over 2 years and cancelled. They’re asking for a churn by tenure chart to help them be more strategic and targeted for all their subscribers.

Locate the dashboard section labeled CHALLENGE 2 and replace it with a chart widget.

Add Churn Tenure as the query name.

Add a calculation that divides the number of churned subscribers (Churn = "Yes") by the total number of subscribers. Churned subscribers will be the numerator, total subscribers will be the denominator.

Add a toggle widget above the Churn Tenure chart.

Add Tenure Length as the display label.

Add the following custom definition to the widget.

Tenure Length (Display)	Length of Tenure (Value)
High Risk	1 to 12 months
Medium Risk	13 to 24 months
Low Risk	25 to 36 months
Bind the Tenure Length toggle widget to the Churn Tenure chart and have it filter the Tenure field. Your solution should look similar to the example below.

The Churn by Tenure chart, showing a High Risk percentage of 14.74 percent.

Calculate Subscriber Acquisition Costs
Beattie Media offers unlimited service plans, which are driven by paid subscriptions. Every subscriber who cancels their service shrinks their subscriber base. The smaller the subscriber pool gets, the more expensive it becomes to lure replacement subscribers, which they have estimated to cost $950.00 (USD) per household. Service cancellations put pressure on Beattie Media to make up for itinerant subscribers with new ones.

Arnas and Olivia are asking you to create a chart that displays subscriber revenue by state and attrition costs spent to make up for the subscribers they lost. Since you were able to categorize tenure, they also want to see attrition costs faceted by tenure.

Locate the dashboard section labeled CHALLENGE 3 and replace it with a chart widget.

Add Subscriber Revenue as the query name.

In the query, create a bar chart that sums the TotalCharges field and groups it by the Region field.

Create another query, with Attrition Cost as the name, that calculates subscriber attrition cost, [Churned Subscribers (Churn = ‘Yes’) x $950.00].

Use the projection name attrCost for your calculation in the previous query.

Add a reference line to the Subscriber Revenue chart.

Create a results binding that displays attrition cost in the reference line. Also, make it possible for the reference line value to filter by length of tenure from the Tenure Length toggle.

Your solution should look similar to this example.

A bar chart showing TotalCharges by region, with a reference line displaying attrition cost.

Compare Churn to Subscriber CSATs
A sizable portion of Beattie Media’s subscriber base comes from their partnership with OEM manufacturers, which includes PC and television manufacturers, to name a few. These companies have agreed to carry Beattie Media’s app on their equipment to access streaming content on their devices.

These subscribers were asked to rank their satisfaction (1 = Extremely Dissatisfied to 10 = Extremely Satisfied) with their streaming service. Arnas and Olivia are interested in seeing the regions and OEM manufacturers where low CSATs and low tenure are occurring.

Locate the dashboard section labeled CHALLENGE 4 and replace it with two chart widgets.

On the first chart add Beattie Survey as the query name.

Calculate average Tenure using the Tenure field from the Beattie Subs dataset and average CSAT from using the CSAT field from the Beattie OEM Survey dataset.

On the second chart add OEM as the query name.

Group data from the Beattie OEM Survey dataset by the OEM field and add a count of rows measure, and display as a treemap chart.

Confirm the treemap chart facets on selections from the pyramid chart.

Add a chart marker to the Beattie Survey chart for the first state with the lowest average CSAT score. It will be a hard-coded marker to help validation assess your solution.

Consider the information below as you develop your query.
Every subscriber in the Beattie OEM Partners file has a minimum of one record in Beattie Subscribers.
Beattie Media’s Account Managers are assigned to an OEM partner and oversees the relationship.
Group the datasets using the Account Manager and Region fields.
Round the output for CSAT and Tenure to whole numbers.
Sort the results by CSAT scores in ascending order.
Present your solution as a pyramid chart.
Your solution should look similar to this example.

A Pyramid chart displaying average CSAT and Tenure by region, and a treemap chart displaying subscribers grouped by OEM manufacturers.

Deliver a Solution to Reduce Subscriber Attrition
The investment bank Beattie Media hired suggests that contracts of at least 2 years can help with the image of more stable earnings and likely lead to renewals. Beattie Media hasn’t insisted on lengthy contracts because they know it’s a turnoff to their current and potential subscribers. Past promotions have bought Beattie Media a few extra months at best, but they haven’t discovered a winning pattern for longer tenure.

You tell Arnas and Olivia about Einstein Discovery and its fast, accessible, and predictive insights. You lay out the expectation that this will be an iterative process. Arnas and Olivia agree and are excited to see what you come up with. You also tell them you’ll create a mock-up of how predictions and prescriptions from Einstein Discovery will appear on subscribers’ service records. Arnas and Olivia love this idea and would like this information to be on hand to assist their Customer Success Agents.

Your task is to analyze the dataset and produce a predicted subscriber tenure.

Create a story in Einstein Discovery
Create an “Insights & Predictions” story in Manual mode using the Beattie Subs dataset to generate a goal to maximize subscriber tenure.
Review all the fields used in the story and create a new story version by removing any fields which might be contributing to data leakage. Hint there is one field that should not be used in the predictive model because it is only populated when the record reaches the terminal state.
Review any date field(s) used in the model. Should you be including the year? Consider any new records that will be scored with this model. Will the predictive model know how to handle the year? Consider focusing on “day of week” or “month of year”.
Explore model metrics and make sure this model is good enough to be deployed.
Deploy Einstein Discovery Prediction
Once you have tuned the story, use these steps to deploy a new prediction and connect it to the Subscriber object.
Name your prediction Predicted Tenure.
Connect your prediction to the Subscriber object.
Map all the fields from the story to the Subscriber object.
Create a new Prediction Field and label it as Predicted Tenure.
Select Contract and Payment Method as Action Variables.
Review and Deploy the Model.
Add Einstein Prediction Lightning Card to Subscriber Record Lightning Page
Using the Lightning App Builder, Create a Record Page for the Subscriber Object
Name the page Default.
Choose Clone Salesforce Default Page and select Grouped View Default.
Drag and drop the Einstein Predictions Lightning Component into the Right Side Panel
In the Einstein Predictions setup panel, click in the search box under Prediction and choose Predicted Tenure.
Activate the page and assign as Org Default for the Desktop.
Add Prediction field to Subscriber List View
Using Object Manager, navigate to the Subscriber Object and locate the Predicted Tenure field.
Set the Field Level Security such that the field is visible to your profile.
Navigate to the Subscriber Tab.
Create a new List View Called All Subscribers.
Include: Subscriber Name, Predicted Tenure and any other fields you wish to show up and save the list view.
Notice the Predicted Tenure field is blank. This is because new predictions are only generated after a record is created or updated.
View Predictions and Generate New Predictions
Navigate to any Subscriber Record.
Notice the prediction displayed in the lightning card.
Make a change to one of the top predictive factors fields and save the record.
Navigate back to the list view and verify you see a value for Predicted Tenure for the record which was updated.
Note
Note
Before you begin the challenges, please review Tableau CRM and Einstein Discovery Insights Specialist: Trailhead Challenge Help.


Ready to Tackle This Superbadge?
You’ll be doing the work for this superbadge in your own hands-on org. Each superbadge has unique org requirements, configurations, licenses, and restrictions. Follow the steps in the Prework and Notes section carefully to set up a new org for this superbadge; this might involve installing a package into a new Trailhead Playground or signing up for a special Developer Edition org.

To create a new Trailhead Playground now, click Launch. To create a special Developer Edition org, follow the steps in Prework and Notes.


bsharphd@beattiemedia.de
Created on 4/17/2022
Complete each challenge to earn your superbadge
1
Quiz: Credential Security
Answer questions about superbadge credentials and the Trailhead Credential and Certification Program. Please review the Superbadge Challenge Help article for information about the Salesforce Certification Program information and Superbadge Code of Conduct.

+500 points
2
Calculate Subscriber Churn Rate
Create a line chart that displays quarterly churn rate.

3
Display Churn by Tenure
Create a ratings chart that displays churn by tenure. Configure the chart to filter by length of tenure.

4
Calculate Subscriber Acquisition Costs
Create a bar chart that displays subscriber revenue by state, and attrition costs spent to make up for lost subscribers.

5
Compare Churn to Subscriber CSATs
Create two charts for subscribers acquired through original equipment manufacturer (OEM) relationships. The first chart will be a pyramid chart to display average CSAT scores and tenure by region. The second chart will be a treemap that displays the number of subscribers by OEM.

6
Deliver a Solution to Reduce Subscriber Attrition
Note: The requirements for this challenge changed because of new functionality introduced in recent releases. Analyze a dataset, create a story, and add its prediction and prescriptions to a Salesforce object.