### Display Churn by Tenure
Beattie Media’s wheeling and dealing to make their newer subscribers happy has also come at a cost to their loyal subscribers, who were there at the beginning. Arnas and Olivia are dismayed to hear their longtime subscribers are feeling ignored and starting to lose their sense of loyalty. These once-steadfast subscribers are also cancelling their services for better deals. Arnas and Olivia would like to monitor churn within subscriber tenure. For example, measure the number of subscribers who’ve been with them for over 2 years and cancelled. They’re asking for a churn by tenure chart to help them be more strategic and targeted for all their subscribers.

1. Locate the dashboard section labeled CHALLENGE 2 and replace it with a chart widget.
2. Add Churn Tenure as the query name.
3. Add a calculation that divides the number of churned subscribers (Churn = "Yes") by the total number of subscribers. Churned subscribers will be the numerator, total subscribers will be the denominator.
4. Add a toggle widget above the Churn Tenure chart.
5. Add Tenure Length as the display label.
6. Add the following custom definition to the widget.

| Tenure Length (Display) | Length of Tenure (Value)|
|-------------------------|-------------------------| 
| High Risk | 1 to 12 months |
| Medium Risk | 13 to 24 months |
| Low Risk | 25 to 36 months |

Bind the Tenure Length toggle widget to the Churn Tenure chart and have it filter the Tenure field. Your solution should look similar to the example | below.