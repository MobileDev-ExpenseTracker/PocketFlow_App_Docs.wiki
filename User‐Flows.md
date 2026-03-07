# User Flows

## User Flow 1: Sign Up
1. User opens app
2. Clicks Sign Up
3. Enters information
4. Receives confirmation

flowchart TD

A[Open App] --> B[Dashboard]

B --> C[Click Add Transaction]

C --> D{Select Transaction Type}

D -->|Expense| E[Enter Amount]

E --> F[Choose Category]

F --> G[Enter Description]

G --> H[Select Date]

H --> I[Click Save]

I --> J[Save to Database]

J --> K[Update Transaction History]

K --> L[Display New Expense]


## User Flow 2: Main Feature
1. ...
