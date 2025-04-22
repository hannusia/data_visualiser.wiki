## Upload functionality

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
| TC056        | Line Chart Support     | Upload CSV with date and numerical values              | Line chart is rendered correctly              |    not implemented    |
| TC057        | Pie Chart Option       | Upload CSV with categories and values                  | Pie chart is displayed or available to select |  not implemented      |
| TC058        | Scatter Plot Support   | Upload CSV with two continuous numeric variables       | Scatter plot option is enabled                |     not implemented   |
| TC059        | Chart Toggle Buttons   | Upload data and try switching chart types              | Chart updates according to selected type      |    not implemented    |
| TC060        | Chart with Missing Data| Upload CSV with missing values in some rows            | Chart renders with gaps or handles gracefully |  not implemented      |
| TC061        | Chart with Negative Values | Upload CSV with positive and negative numbers     | Chart correctly displays both value ranges    |  not implemented      |
| TC062        | High-Density Chart     | Upload CSV with 1000+ points                           | Chart is scrollable, zoomable, or legible     |    not implemented    |
| TC063        | Chart Tooltip Accuracy | Hover over chart bars or points                        | Tooltip shows accurate data point info        |   not implemented     |
| TC064        | Chart Legend Behavior  | Upload CSV with multiple series (columns)              | Legend appears and can be toggled             |    not implemented    |
| TC065        | Chart Axis Labeling    | Upload CSV with long column names                      | Axis labels are truncated or wrapped properly |  not implemented      |

## User experience
| Test Case ID |        Feature         |                   Steps to Execute                    |                   Expected Result                   | Status |
|:------------:|:----------------------:|:-----------------------------------------------------:|:----------------------------------------------------:|:------:|
| TC066        | File Name Display      | Upload a file via browse                              | File name appears next to the "browse" button        |        |
| TC067        | Drag-and-Drop Upload   | Drag CSV file into drop area                          | File is accepted and preview is shown                |        |
| TC068        | UI Responsiveness      | Resize browser window to mobile size                  | UI adapts for smaller screens                        |        |
| TC069        | Keyboard Navigation    | Navigate through inputs and buttons with Tab key      | Focus moves logically and visibly                    |    -    |
| TC070        | Button Disabled State  | Click "upload" button without selecting a file        | App shows alert or prevents action                   |        |
| TC071        | Multiple Uploads       | Upload different files one after another              | Chart and table update accordingly                   |        |
| TC072        | File Size Limit        | Try uploading a large CSV (>5MB, if supported)        | File is processed or error is shown if unsupported   |        |
| TC073        | Theme Contrast Check   | Verify contrast of text/buttons against background    | All elements have accessible contrast ratios         |    -    |
| TC074        | Cancel Button Behavior | Click "cancel" after selecting a file                 | File input clears and no preview/chart is shown      |        |
| TC075        | Input Validation Bypass| Manually modify file input via dev tools              | App still validates file type and handles properly   |    -    |

## Visualization integrity
| Test Case ID |         Feature         |                        Steps to Execute                        |                   Expected Result                    | Status |
|:------------:|:-----------------------:|:---------------------------------------------------------------:|:----------------------------------------------------:|:------:|
| TC076        | Column Mismatch         | Upload CSV with uneven number of columns                        | App handles gracefully or displays error            |        |
| TC077        | Headerless CSV          | Upload a CSV file without headers                               | App infers or shows column names as generic (e.g., A, B, C) |        |
| TC078        | Special Characters      | Upload a CSV with special characters (ñ, ü, €, 漢字, etc.)       | Table and chart render correctly                    |        |
| TC079        | HTML Injection Attempt  | Include HTML/JS in a CSV cell                                   | HTML is escaped and not rendered                    |    not implemented    |
| TC080        | Duplicate Columns       | Upload CSV with duplicated column names                         | Chart uses correct data, handles duplicates         |        |
| TC081        | Large Dataset           | Upload CSV with 10,000+ rows                                    | Preview limited, chart remains responsive           |        |
| TC082        | Missing Data Fields     | Upload CSV with missing values in cells                         | Table shows gaps; chart handles gracefully          |        |
| TC083        | Whitespace Trimming     | Upload CSV with leading/trailing spaces                         | Spaces are trimmed or shown as-is, consistently     |        |
| TC084        | Date Column             | Upload CSV with date/time column                                | Dates shown properly in table, not charted          |        |
| TC085        | Mixed Data Types        | Upload column with both strings and numbers                     | Chart uses only valid numeric rows                  |        |
| TC086        | Malformed CSV           | Upload file with irregular CSV format                           | App shows error or fallback behavior                |        |
| TC087        | JSON File Support       | Upload a valid .json file                                       | App parses and displays data                        |   not implemented     |
| TC088        | XLSX File Support       | Upload a valid .xlsx file                                       | App parses and displays data                        |  not implemented      |
| TC089        | Manual Chart Switch     | After uploading, switch between bar/line/pie charts             | Chart updates correctly                             |   not implemented     |
| TC090        | Chart with Same Values  | Upload CSV where all y-values are the same                      | Chart renders with flat bars                        |        |
| TC091        | Invalid File Extension  | Rename TXT to CSV and upload                                    | App detects invalid format                          |    -    |
| TC092        | Accessibility: ARIA     | Check upload area for appropriate ARIA labels                   | ARIA roles are present and accurate                 |      not implemented  |
| TC093        | Accessibility: Focus    | Navigate with keyboard and check focus visibility               | All interactive elements highlight on focus         |   not implemented     |
| TC094        | Visual Regression       | Reload same file and compare chart/table consistency            | Output matches previous load                        |        |
| TC095        | Unicode Support         | Upload CSV containing Unicode emoji and symbols                 | Emojis render correctly                             |        |
| TC096        | Tooltip on Chart        | Hover over a chart bar                                          | Tooltip displays label and value                    |        |
| TC097        | Chart Axis Scaling      | Upload data with large y-axis variation                        | Y-axis scales dynamically                           |        |
| TC098        | Drag Event Cancellation | Drag an unsupported file and drop it                            | Drop zone shows error or ignores                    |        |
| TC099        | Empty Column Handling   | Upload CSV with empty column headers                            | App displays placeholder names or error             |        |
| TC100        | Multi-chart Layout      | Upload multiple files back-to-back                             | Each chart replaces or adds to layout appropriately |   not implemented     |

## Defects
* TC005
* TC069
* TC073
* TC075
* TC091