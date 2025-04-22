## Upload Functionality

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

## UI behavior
| Test Case ID |         Feature          |                   Steps to Execute                   |                Expected Result                 | Status |
|:------------:|:------------------------:|:----------------------------------------------------:|:----------------------------------------------:|:------:|
| TC016        | Button Hover Effect      | Hover over the "upload" button                       | Button background changes color                |        |
| TC017        | Mobile Responsiveness    | Open app on a phone or small screen                  | Layout adjusts to fit screen, no overflow      |        |
| TC018        | Multiple File Upload     | Try selecting multiple files                         | Only one file is accepted                      |        |
| TC019        | Keyboard Accessibility   | Tab through interface elements                       | All interactive elements are reachable         |        |
| TC020        | Enter Key Upload         | Select file and press "Enter"                        | File is uploaded and previewed                 |        |
| TC021        | Load Button Disabled     | No file selected, click "upload"                     | Alert shown, nothing crashes                   |        |
| TC022        | Chart Canvas Visibility  | Upload valid CSV with numeric values                 | Chart canvas becomes visible                   |        |
| TC023        | Upload After Cancel      | Cancel after first upload, then upload new file      | New file replaces previous preview/chart       |        |
| TC024        | File Type Display        | Upload a `.csv` file                                 | Show file name with extension (e.g. `file.csv`) |        |
| TC025        | Background Color Change  | Drag file over drop zone                             | Background of drop zone changes (e.g. to blue) |        |
| TC026        | Upload Without Interaction | Load page, do not interact, wait 30s               | App remains idle, no unexpected changes         |        |
| TC027        | Long Header Names        | Upload CSV with long column headers                  | Header text wraps or fits without overflow      |        |
| TC028        | Numeric Parsing Accuracy | Upload CSV with float and integer columns            | Chart shows correct values                     |        |
| TC029        | Malformed CSV Upload     | Upload file with missing commas or bad format        | Error or warning is displayed                  |        |
| TC030        | Reload Page              | Upload file, then refresh browser                    | Page resets, previous file not loaded           |        |

## Advanced interaction scenarios
| Test Case ID |         Feature          |                    Steps to Execute                     |                  Expected Result                 | Status |
|:------------:|:------------------------:|:--------------------------------------------------------:|:------------------------------------------------:|:------:|
| TC031        | Rapid File Switching     | Upload file A, then quickly upload file B                | File B replaces A with updated preview/chart     |        |
| TC032        | Upload While Loading     | Try uploading another file while first is loading        | Second file is either queued or first upload completes |        |
| TC033        | Unicode File Names       | Upload a file with non-ASCII characters in filename      | File is accepted, name displayed correctly       |        |
| TC034        | Extremely Large File     | Upload a CSV file with 10,000+ rows                      | App does not crash, processes file or shows error|        |
| TC035        | No Headers in CSV        | Upload CSV without a header row                          | App handles gracefully or shows warning          |        |
| TC036        | Same File Re-upload      | Upload file, then re-upload the exact same file          | File is reloaded, preview/chart refreshed        |        |
| TC037        | JSON File Upload         | Upload a `.json` file                                    | Parsed and shown correctly or not allowed        |        |
| TC038        | XLSX File Upload         | Upload a `.xlsx` file                                    | Either error message or support for XLSX parsing |        |
| TC039        | Screen Reader Support    | Use a screen reader to navigate                          | Screen reader reads all important elements       |        |
| TC040        | Form Validation          | Click upload with no file, inspect form behavior         | Validation prevents submission                   |        |
| TC041        | Chart Resize on Window   | Resize browser window after chart loads                  | Chart resizes responsively                       |        |
| TC042        | Table Scroll Behavior    | Upload file with many columns                            | Horizontal scrolling enabled                     |        |
| TC043        | Upload Cancel Button     | Upload a file, then press "cancel"                       | Upload is reset, preview/chart cleared           |        |
| TC044        | File Input Reset         | Press "cancel", check if file input resets               | File name is cleared, no file remains selected   |        |
| TC045        | Special Characters in CSV| Upload CSV with special characters in cells              | Characters are rendered correctly in preview     |        |

## Accessibility
| Test Case ID |        Feature         |                   Steps to Execute                    |                Expected Result                | Status |
|:------------:|:----------------------:|:-----------------------------------------------------:|:---------------------------------------------:|:------:|
| TC046        | Keyboard Navigation    | Use `Tab` to navigate between all interactive elements | All controls are focusable and accessible     |        |
| TC047        | Screen Reader Support  | Use screen reader to interact with upload form         | Descriptive labels and role announcements     |        |
| TC048        | Mobile Responsiveness  | Open app on mobile or resize window to mobile width    | Layout adjusts properly, no horizontal scroll |        |
| TC049        | Color Contrast         | Check text and background color contrast               | Meets WCAG AA/AAA contrast requirements       |        |
| TC050        | Language Toggle (if available) | Switch to another language (if supported)       | All UI elements are translated correctly      |        |
| TC051        | Focus Ring Visibility  | Navigate with keyboard only                            | Visible focus indicators for all elements     |        |
| TC052        | Drag and Drop Feedback | Drag file over drop area                                | Drop zone highlights visually                 |        |
| TC053        | File Type Labeling     | Upload various supported formats (csv/json/xlsx)       | Correct icon or label is shown (if any)       |        |
| TC054        | Tooltip on Hover       | Hover over chart bars or buttons                       | Helpful tooltip or alt text is shown          |        |
| TC055        | File Input Reset Logic | Upload, cancel, and reupload same file                 | Input accepts same file after cancel          |        |

## Chart variety
| Test Case ID |        Feature         |                    Steps to Execute                    |                Expected Result                | Status |
|:------------:|:----------------------:|:------------------------------------------------------:|:---------------------------------------------:|:------:|
| TC056        | Line Chart Support     | Upload CSV with date and numerical values              | Line chart is rendered correctly              |        |
| TC057        | Pie Chart Option       | Upload CSV with categories and values                  | Pie chart is displayed or available to select |        |
| TC058        | Scatter Plot Support   | Upload CSV with two continuous numeric variables       | Scatter plot option is enabled                |        |
| TC059        | Chart Toggle Buttons   | Upload data and try switching chart types              | Chart updates according to selected type      |        |
| TC060        | Chart with Missing Data| Upload CSV with missing values in some rows            | Chart renders with gaps or handles gracefully |        |
| TC061        | Chart with Negative Values | Upload CSV with positive and negative numbers     | Chart correctly displays both value ranges    |        |
| TC062        | High-Density Chart     | Upload CSV with 1000+ points                           | Chart is scrollable, zoomable, or legible     |        |
| TC063        | Chart Tooltip Accuracy | Hover over chart bars or points                        | Tooltip shows accurate data point info        |        |
| TC064        | Chart Legend Behavior  | Upload CSV with multiple series (columns)              | Legend appears and can be toggled             |        |
| TC065        | Chart Axis Labeling    | Upload CSV with long column names                      | Axis labels are truncated or wrapped properly |        |
