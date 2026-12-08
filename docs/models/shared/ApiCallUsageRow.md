# ApiCallUsageRow


## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `billableCalls`                                                          | *double*                                                                 | :heavy_check_mark:                                                       | Billable API calls: the calls that count toward the plan and the invoice |
| `day`                                                                    | *Optional\<String>*                                                      | :heavy_minus_sign:                                                       | Day of the calls (UTC, YYYY-MM-DD); present when grouped by day          |
| `environment`                                                            | *Optional\<String>*                                                      | :heavy_minus_sign:                                                       | Environment of the calls; present when grouped by environment            |
| `nonBillableCalls`                                                       | *double*                                                                 | :heavy_check_mark:                                                       | API calls that are not billable (total_calls minus billable_calls)       |
| `totalCalls`                                                             | *double*                                                                 | :heavy_check_mark:                                                       | All API calls, billable or not                                           |