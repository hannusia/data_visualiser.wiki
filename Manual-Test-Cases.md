| Test Case ID |         Feature        |             Steps to Execute            |            Expected Result            | Status |
|:------------:|:----------------------:|:---------------------------------------:|:-------------------------------------:|:------:|
| TC001        | File Upload            | Upload a valid .csv file                | File is accepted and preview is shown |        |
| TC002        | File Upload Validation | Upload a non-CSV file                   | Error message is shown                |        |
| TC003        | Data Preview Table     | Load a CSV with more than 10 rows       | Only first 10 rows are shown in table |        |
| TC004        | Chart Rendering        | Upload valid CSV with 2 numeric columns | Bar chart is rendered                 |        |
| TC005        | Empty File Upload      | Upload an empty file                    | Show an error / nothing loads         | -      |
|              |                        |                                         |                                       |        |