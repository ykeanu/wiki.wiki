# Create New Recurring Transaction

![](https://i.imgur.com/X6YfL9A.gif)

## Steps to Create
1. On the _Reccuring Transactions table_, click `+New Income` or `+New Expense` to populate a 60-days of bank transactions for a user.
2. Double click a _transaction_ on the _60-day history table_ to populate the create form with data.
3. Fill in the appropriate fields and click the `Edit` button to submit.

## Fields
- `Bank Transaction Id` - Identifier associated with one transaction.
- `Bank Account Id` - Identifier associated with one bank account.
- `Interval` - How often a transaction occurs.
  - **WEEKLY**: Transaction that occurs every week on a specific day.
  - **BIWEEKLY**: Example is when paydays occur every other Friday.
  - **SEMI_MONTHLY**: Example is when paydays occur on the 15th day and the last day of every month.
  - **MONTHLY**: Transaction that occurs ever month on a specific day (pay rent every 1st of the month).
  - **WEEKDAY_MONTHLY**: Transaction that occurs on the weekday of a month. For example, pay occurs on the first monday of every month.


- `Params` - Values indicating schedule of recurring transaction.
## How to fill in Params
1. First, type in square brackets `[]`.
2. Then, type double quotes inside of square brackets `[""]`. (if number value, don't use quotes `[]`
3. Lastly, move text cursor into double quotes and input value. It should look like this
```js
[
  "friday"
]
```

## Example params
###
***
- _Interval_: **WEEKLY**
- _Options_: `"monday"`, `"tuesday"`, `"wednesday"`, `"thursday"`, `"friday"`, `"saturday"`, `"sunday"`
- Param value must be lowercased weekday.
```js
[
  "monday"
]
```
***
- _Interval_: **BIWEEKLY**
- _Options_: `"monday"`, `"tuesday"`, `"wednesday"`, `"thursday"`, `"friday"`, `"saturday"`, `"sunday"`
- Param value must be lowercased weekday.
```js
[
  "friday"
]
```
***
- _Interval_: **SEMI_MONTHLY**
- _Options_: `1`, `2`, `3`, etc. `-1` represents last day of month.
- Params should contain two numbers for days in a month. No quotes.
```js
[
  15,
  -1
]
```
***
- _Interval_: **MONTHLY**
- _Options_: `1`, `2`, `3`, etc. `-1` represents last day of month.
- Params should contain one number for a day in a month. No quotes.
```js
[
  4
]
```
***
- _Interval_: **WEEKDAY_MONTHLY**
- _Options_: `1`, `2`, `3`, etc. AND `"monday"`, `"tuesday"`, etc.
- Params should contain one number for a day in a month (no quotes) and a lowercased weekday (with quotes).
```js
[
  4,
  "monday"
]
```