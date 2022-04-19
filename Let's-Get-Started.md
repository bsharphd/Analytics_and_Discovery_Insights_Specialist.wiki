### Standard Objects
Standard objects won’t be used for the hands-on challenges.

### Custom Objects
Subscriber— Beattie Media’s phone, Internet, and streaming subscribers.

| Field	| Definition|
|-------|-----------|
| Account Manager | Account owner’s ID |
| Rep Name | Account owner’s full name |
| Account Number | Subscriber’s account number |
| Name | Subscriber’s full name |
| Address | Subscriber’s street address |
| Subscription Date | Subscriber’s sign-up date |
| Senior Citizen | Whether the subscriber is a senior citizen or not (1, 0) |
| Partner | Whether the subscriber is associated with an OEM partner (Yes, No) |
| Dependents | Whether the subscriber has dependents or not (Yes, No) |
| Tenure | Number of months the subscriber has stayed with the company |
| Phone Service | Whether the subscriber has a phone service or not (Yes, No) |
| Multiple Lines | Whether the subscriber has multiple lines or not (Yes, No, No phone service) |
| Internet Service | Subscriber’s Internet service (DSL, Fiber optic, No) |
| Modem Age | Leased modem age (New, Less than 1 year, 1 - 2 years, > 4 years) |
| Online Security | Whether the subscriber has online security or not (Yes, No, No Internet service) |
| Online Backup	| Whether the subscriber has online backup or not (Yes, No, No Internet service) |
| Device Protection | Whether the subscriber has device protection or not (Yes, No, No Internet service) |
| Tech Support | Whether the subscriber has a tech support contract or not (Yes, No, No Internet service) |
| Streaming TV | Whether the subscriber has streaming TV or not (Yes, No, No Internet service) |
| Streaming Movies | Whether the subscriber has streaming movies or not (Yes, No, No Internet service) |
| Contract | The contract term of the subscriber (Month-to-month, One year, Two year) |
| Paperless Billing | Whether the subscriber has paperless billing or not (Yes, No) |
| Payment Method | The subscriber’s payment method (Electronic check, Mailed check, Bank transfer (automatic), Credit card (automatic)) |
| Monthly Charges | The amount charged to the subscriber monthly |
| Total Charges	| The total amount charged to the subscriber |
| Churn | Whether the subscriber churned or not (Yes or No) |
| Churn Date | Service cancellation date |
| Latitude | Subscriber location |
| Longitude | Subscriber location |
| Postal Code | Subscriber’s postal code |
| Region | Subscriber’s home state (US) |

### External Files
Beattie Subs—comma-separated values file (CSV) of Beattie Media’s phone, Internet, and streaming subscribers (see Subscriber object metadata).

Beattie OEM Survey—comma-separated values file (CSV) listing Beattie Media’s subscriber base acquired through original equipment manufacturer (OEM) partnerships.

| Field | Definition |
|-------|------------|
| Account Manager | Account owner’s ID |
| Rep Name | Account owner’s full name |
| Account Number | Subscriber’s account number |
| Subscription Date | Subscriber’s sign-up date |
| Region | Subscriber’s home state (US) |
| OEM | OEM partner name |
| OEM Type | OEM industry (Cable Provider, Media Player, PC Manufacturer, Phone Manufacturer, Television Manufacturer) |
| CSAT | Subscriber satisfaction rating (1–10) |

### Requirements Overview
* Calculate Subscriber Churn Rate
* Display Churn by Tenure
* Calculate Subscriber Acquisition Costs
* Compare Churn to Subscriber CSATs
* Deliver a Solution to Reduce Subscriber Attrition