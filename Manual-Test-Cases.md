# Test Upload Functionality

| Test Case ID |         Feature        |             Steps to Execute            |            Expected Result            | Status |
|:------------:|:----------------------:|:---------------------------------------:|:-------------------------------------:|:------:|
| TC001        | File Upload            | Upload a valid .csv file                | File is accepted and preview is shown |        |
| TC002        | File Upload Validation | Upload a non-CSV file                   | Error message is shown                |        |
| TC003        | Data Preview Table     | Load a CSV with more than 10 rows       | Only first 10 rows are shown in table |        |
| TC004        | Chart Rendering        | Upload valid CSV with 2 numeric columns | Bar chart is rendered                 |        |
| TC005        | Empty File Upload      | Upload an empty file                    | Show an error / nothing loads         | -      |
| TC006        | File Name Display      | Upload file via browse or drag-and-drop | File name appears next to "browse" button |    |
|TC007         | Cancel Button          | Upload a file, then click "cancel"      | Preview and chart sections are hidden |        |
|TC008         | Large CSV Preview      | Upload a CSV with 1000 rows | Only first 10 rows displayed in preview table ||  
|TC009 | Column Labeling | Upload CSV with headers Name, Price | Table shows correct column labels |  |
|TC010 | Drag and Drop Upload | Drag and drop valid CSV into drop zone | File is accepted and preview is shown | | 
|TC011 | Highlight on Drag Over | Drag a file over drop zone | Drop zone background changes (highlighted) |  |
|TC012 | Non-Numeric Chart Field | Upload CSV with one numeric and one text column | Chart does not render or shows appropriate message | | 
|TC013 | File with Empty Cells | Upload a file with missing values in some cells | Empty cells are shown in the preview |  |
|TC014 | Re-uploading Same File | Upload the same file twice in a row | Preview and chart update without duplication |  |
