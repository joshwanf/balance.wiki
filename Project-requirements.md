# Proposal

Balance is a budgeting app.
The idea is to Find Your Balance and come out on top of your debts.

# Features

1. Account setup
    1. User: a Balance user
    1. Institution: a financial institution
    1. Account: an account at an Institution
1. Budget planning
    1. Budget: top level collection of Categories that represent how to balance total available money
    1. Category: group names within a Budget to organize all related CategoryItems
    1. CategoryItem: a single item to group related Transactions
1. Transaction tracking
    1. Transaction: a single transaction that adds or removes from the total available money
1. Budget analysis
    1. View spending by time and group by Category
    1. View spending by Category and group by time

> Projects must have a minimum of 2 working CRUD features and base requirements (User Auth) completed by final grading on 12/2/2024. Only the live site will be used for grading. [...]
>The first feature has to be full CRUD. and the second feature can be 3/4 CRUD or full CRUD. In the example above, the bookings feature has the create, read, and Delete. Ideally, update and delete perform the same action so this feature would be considered 3/4 CRUD.

- Users (Auth): create, read
- Institution: create, read, update, destroy
- Account: create, read, update, destroy
- Budget: create, read, update, destroy
- Category: create, read, update, destroy
- CategoryItem: create, read, update, destroy
- Transaction: create, read, update, destroy