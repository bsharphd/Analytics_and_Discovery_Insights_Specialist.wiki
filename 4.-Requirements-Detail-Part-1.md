### Calculate Subscriber Churn Rate
Accurately calculating subscriber churn is going to be critical to Beattie Media’s plans to go public. Cancellation rates for their streaming services have been high because some subscribers only sign up for their favorite programs, such as _Keeping Up with the Real Housewives In Paradise_, _The Walking Handmaids_, or their favorite sporting event.

To help them safeguard their revenue and profits, Arnas and Olivia are asking for a chart that can help them get a better understanding of Beattie Media’s churn rate from quarter to quarter.

1. Open the Beattie Media dashboard and put it in Edit mode.
2. Locate the dashboard section labeled CHALLENGE 1 and replace it with a chart widget.
3. Use the Beattie Subs dataset.
4. Add Churn Rate as the query name.
5. Create a Churn Rate field which shows the percentage of subscribers who cancelled their service in a quarter. Beattie Media’s definition of churn is:

![](https://github.com/bsharphd/Analytics-and-Discovery-Insights-Specialist/blob/main/churn_rate.png)

* Churn Rate needs the data to be organized by quarterly subscriber activity (sign ups and cancellations). For example, using a projection such as, ActivityDate_Year and ActivityDate_Quarter can be used to group data by Subscription Date and Churn Date.
* There are some quarters in the Beattie Subs file with only one type of activity, for example, no service sign ups, just cancellations. Keep this in mind as you group, cogroup, or union your data streams.
* The calculation you're asked to create in this challange is tough, but Arnas and Olivia have confidence in you! Use the table in the above Churn Rate graphic to help you devise your formula for this challenge.

1. Present your solution as a Line chart.
2. Add a chart marker to the first quarter on your chart that's reporting a churn rate. It will be a hard-coded marker to help validation assess your solution.
3. Save your dashboard as Beattie Media Executive Dashboard in the Beattie app.
4. Your solution should follow this example.

![](https://github.com/bsharphd/Analytics-and-Discovery-Insights-Specialist/blob/main/challenge_1.png)
