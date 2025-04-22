| Test Case ID |      Feature      |              Steps to Execute              |            Expected Result            | Status |
|:------------:|:-----------------:|:------------------------------------------:|:-------------------------------------:|:------:|
| SMK001       | App Load          | Visit the website URL                      | Home screen loads without error       |        |
| SMK002       | Upload Button     | Check if the "Browse" button is clickable  | File dialog opens                     |        |
| SMK003       | Drag and Drop     | Drag a valid CSV file into drop area       | File is selected                      |        |
| SMK004       | File Acceptance   | Upload a valid CSV file                    | File is accepted without error        |        |
| SMK005       | Table Rendering   | Upload a valid CSV with multiple rows      | Preview table displays                |        |
| SMK006       | Chart Rendering   | Upload valid CSV with numeric data         | Chart appears                         |        |
| SMK007       | Upload Button UI  | Upload a file and click "Upload"           | Table and chart appear                |        |
| SMK008       | File Re-upload    | Upload a second valid file                 | Table and chart update accordingly    |        |
| SMK009       | Unsupported File  | Upload a .txt or .exe file                 | App shows error message               |        |
| SMK010       | No File Selected  | Click "Upload" with no file chosen         | Alert shown to select a file          |        |
