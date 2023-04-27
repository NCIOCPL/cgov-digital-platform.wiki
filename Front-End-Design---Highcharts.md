# FactBook Developer Documentation

### Overview
Highchart driven charts for FactBook are populated by data contained within JSON formatted files.
These files reside in Drupal CMS, and the data file(s) in Drupal get retrieved with a call to the
location where they reside in the CMS by the page containing the corresponding chart(s).

There are <strong>16 charts</strong> in total, with <strong>14</strong> of them currently active, and displayed in FactBook. List of
pages, and their corresponding charts are below.

| Page                                                     | URL                                                                                           | Chart Title                                                                    | Chart Id                        | File Name             | Active |
|----------------------------------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|---------------------------------|-----------------------|--------|
| AIDS Funding History                                     | https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/aids-funding              | AIDS Funding History                                                           | NCI-Chart__aids-funding         | aids-funding          | YES    |
| Professional Judgment and Appropriations                 | https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/bypass-appropriations     | Historical Budget Comparison                                                   | NCI-Chart__appropriations       | bypass-appropriations | YES    |
| Grant and Contract Awards                                | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/grant-contract-awards   | Grant and Contract Awards by State and Institution                             | NCI-Chart__grants-contracts     | grants-contracts      | NO     |
| Comparison of Dollars, Positions & Space                 | https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/comparison                | Comparison of Dollars, Positions, and Space                                    | NCI-Chart__compare-html-amount  | html-amount           | YES    |
| Research Career "K" Awards                               | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/k-awards                | Total Number of K Awards                                                       | NCI-Chart__html-bar             | html-bar              | YES    |
| Research Career "K" Awards                               | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/k-awards                | Percent of Total Research Career Awards Funded                                 | NCI-Chart__kawards-pie          | kawards-pie           | YES    |
| Extramural Funding                                       | https://www.cancer.gov/about-nci/budget/fact-book/data/extramural                             | Extramural Funds                                                               | NCI-Chart__html-extramural      | html-extramural       | YES    |
| Dr. Ruth L. Kirschstein National Research Service Awards | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/nrsa                    | National Research Service Awards (NRSAs) Predoctoral and Postdoctoral Trainees | NCI-Chart__html-nrsa            | html-nrsa             | YES    |
| NIH Management Fund                                      | https://www.cancer.gov/about-nci/budget/fact-book/data/management-fund                        | NIH Management Fund, Service & Supply Fund, and GSA Rent                       | NCI-Chart__management-fund      | management-funds      | YES    |
| Obligations                                              | https://www.cancer.gov/about-nci/budget/fact-book/cancer-moonshot/moonshot-obligations        | Cancer Moonshot and Carryover - Obligations by Mechanism                       | NCI-Chart__moonshot-obligations | moonshot-obligations  | YES    |
| Research Project Grants                                  | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/rpg                     | RPGs Number of Awards                                                          | NCI-Chart__number-rpg-awards    | number-rpg-awards     | YES    |
| Research Project Grants                                  | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/rpg                     | RPGs Average Cost                                                              | NCI-Chart__rpg-cost-per-award   | rpg-cost-per-award    | NO     |
| Research Project Grants                                  | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/rpg                     | Percent Share of Total RPG Funds, ...                                          | NCI-Chart__rpg-funding          | rpg-funding           | YES    |
| NCI and Division Obligations                             | https://www.cancer.gov/about-nci/budget/fact-book/data/obligations                            | Percent Share of Total NCI Dollars                                             | NCI-Chart_obligations-mechanism | obligations-mechanism | YES    |
| Program Structure                                        | https://www.cancer.gov/about-nci/budget/fact-book/data/program-structure                      | Program Structure                                                              | NCI-Chart__program-structure    | program-structure     | YES    |
| Extramural vs Intramural & RMS Funding                   | https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/extramural-intramural-rms | Extramural vs Intramural and RMS Funding                                       | NCI-Chart__rms-funding          | rms-funding           | YES    |

## CDEConfig
The Frontend Globals Config holds the chart data configuration for FactBook. It holds information for the base URL (where all related chart data files are located), and data type (which only currently supports `json` data types).

A snippet of the config for FactBook's setup is shown below
```json
   "chartData": {
    "factBook": {
      "baseUrl": "/about-nci/budget/fact-book",
      "dataType": "json"
    }
   ```

To view the Frontend Globals configuration
In Drupal CMS menu, hover over the Configuration > System, and click on Frontend Globals Config Editor

## Updating Chart Data
In order to update the associated data on the [AIDS Funding History](https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/aids-funding) page for example. You will need to follow the steps below.

1. Once logged in to Drupal CMS for the target environment, hover over the Content menu, and click on the Media sub-menu
2. Enter associated File Name "aids-funding" from the table above in the "Media name" field and click on the "Filter" button
3. Click on the Edit button in the OPERATIONS field for the aids-funding filtered result
4. For the required File field, click on the Remove button to remove the currently associated chart data file
5. Click on the "Choose File" button and select your desired data file to replace the previously removed one. Note the spinning icon, and allow to complete before proceeding to next step
6. Once step above is complete, click the Save button at the bottom of the page
7. Filter again for "aids-funding" entry just edited, and click on edit again
8. At the bottom of the page for the "Change to" field, select ‘Published, and then click Save

### Cache Busting
The response from the call for the data file is cached by the browser. In order for the call to return a response for the updated data file,
an attribute was placed in the HTML block container for each chart with a value that is appended to the request for the data file to invalidate the cache.
This value has to be changed everytime a chart data file has been updated in order to return an updated response.

HTML container block sample:
```html
<div id="NCI-Chart__aids-funding" data-chart-revision="20230314_1"></div>
```
Data file request sample:
https://www.cancer.gov/about-nci/budget/fact-book/aids-funding.json?t=20230314_1

To retrieve updated data for chart on the [AIDS Funding History](https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/aids-funding) page
1. In Drupal CMS menu, hover over the Structure > Block Layout, and click on Custom block library
2. Enter associated File Name "aids-funding" from the table above into the "Block description" field and click on the "Apply" button to filter
3. For "aids-funding" under the "Operations" column, click on the "Edit" button
4. In the "Body" field, look for the HTML div block that contains the attribute "data-chart-revision", and update its value to match existing format "YYYYMMDD_revision-number" (e.g 20230314_1, 20230314_2, ...), and click on the "Save" button
5. Visit the [AIDS Funding History](https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/aids-funding) page containing chart data just updated to see your changes
