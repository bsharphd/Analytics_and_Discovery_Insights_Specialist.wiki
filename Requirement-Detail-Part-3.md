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

