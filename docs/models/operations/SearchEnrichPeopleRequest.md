# SearchEnrichPeopleRequest


## Fields

| Field                                  | Type                                   | Required                               | Description                            |
| -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- |
| `companyDomain`                        | *Optional\<String>*                    | :heavy_minus_sign:                     | People at the company with this domain |
| `connectionId`                         | *String*                               | :heavy_check_mark:                     | ID of the connection                   |
| `limit`                                | *Optional\<Double>*                    | :heavy_minus_sign:                     | The most results to return             |
| `offset`                               | *Optional\<Double>*                    | :heavy_minus_sign:                     | How many results to skip               |
| `query`                                | *Optional\<String>*                    | :heavy_minus_sign:                     | A keyword or name to match             |
| `title`                                | *Optional\<String>*                    | :heavy_minus_sign:                     | Job titles, comma-separated            |