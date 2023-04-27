# FactBook Developer Documentation

### Overview
Highchart driven charts for FactBook are populated by data contained within JSON formatted files.
These files reside in Drupal CMS, and the data file(s) in Drupal get retrieved with a call to the
location where they reside in the CMS by the page containing the corresponding chart(s).

There are <strong>16 charts</strong> in total, with <strong>14</strong> of them currently active, and displayed in FactBook. List of
pages, and their corresponding charts are below.

| Page                                                     | URL                                                                                           | Chart Title                                                                    | Chart Id                        | File Name                                                                                                                                                      | Active |
|----------------------------------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|
| AIDS Funding History                                     | https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/aids-funding              | AIDS Funding History                                                           | NCI-Chart__aids-funding         | [aids-funding](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=c3a80ebf71b94f16acb7edd30562a95d&e=WJYHYE)          | YES    |
| Professional Judgment and Appropriations                 | https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/bypass-appropriations     | Historical Budget Comparison                                                   | NCI-Chart__appropriations       | [bypass-appropriations](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=929d9aa7abdf4b6dafee7fa35949ff1a&e=nVHWsG) | YES    |
| Grant and Contract Awards                                | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/grant-contract-awards   | Grant and Contract Awards by State and Institution                             | NCI-Chart__grants-contracts     | [grants-contracts](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=454120d47e724262a50c8d7d2ba9b906&e=zWHoQu)      | NO     |
| Comparison of Dollars, Positions & Space                 | https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/comparison                | Comparison of Dollars, Positions, and Space                                    | NCI-Chart__compare-html-amount  | [html-amount](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=b2c6b391705246dead10ce4e6a62422f&e=aEuhya)           | YES    |
| Research Career "K" Awards                               | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/k-awards                | Total Number of K Awards                                                       | NCI-Chart__html-bar             | [html-bar](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=996aee7b3455476aa46854961b88a609&e=2eM4ej)              | YES    |
| Research Career "K" Awards                               | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/k-awards                | Percent of Total Research Career Awards Funded                                 | NCI-Chart__kawards-pie          | [kawards-pie](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=55f15c86a444470891ee40e212e40132&e=fIPHd8)           | YES    |
| Extramural Funding                                       | https://www.cancer.gov/about-nci/budget/fact-book/data/extramural                             | Extramural Funds                                                               | NCI-Chart__html-extramural      | [html-extramural](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=4c05f957fa9942cb973b30c418862ae3&e=wIxaM9)       | YES    |
| Dr. Ruth L. Kirschstein National Research Service Awards | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/nrsa                    | National Research Service Awards (NRSAs) Predoctoral and Postdoctoral Trainees | NCI-Chart__html-nrsa            | [html-nrsa](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=303aae04882b4f6fb4aa73ca03de2998&e=sES8w4)             | YES    |
| NIH Management Fund                                      | https://www.cancer.gov/about-nci/budget/fact-book/data/management-fund                        | NIH Management Fund, Service & Supply Fund, and GSA Rent                       | NCI-Chart__management-fund      | [management-funds](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=5f4ceb4015b5465a96a0c19ea2d99868&e=VN6BCU)      | YES    |
| Obligations                                              | https://www.cancer.gov/about-nci/budget/fact-book/cancer-moonshot/moonshot-obligations        | Cancer Moonshot and Carryover - Obligations by Mechanism                       | NCI-Chart__moonshot-obligations | [moonshot-obligations](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=809da0d78db9407baed0b64cdce11ba0&e=gW1eul)  | YES    |
| Research Project Grants                                  | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/rpg                     | RPGs Number of Awards                                                          | NCI-Chart__number-rpg-awards    | [number-rpg-awards](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=e3a638a8c6ae41bab3d0dcf5b3c0cff4&e=f0886I)     | YES    |
| Research Project Grants                                  | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/rpg                     | RPGs Average Cost                                                              | NCI-Chart__rpg-cost-per-award   | [rpg-cost-per-award](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=007a44b01b2e4b268d589945313e9bb5&e=dYmCgq)    | NO     |
| Research Project Grants                                  | https://www.cancer.gov/about-nci/budget/fact-book/extramural-programs/rpg                     | Percent Share of Total RPG Funds, ...                                          | NCI-Chart__rpg-funding          | [rpg-funding](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=f506333493054ba9a1b51144173e388d&e=UxOFz4)           | YES    |
| NCI and Division Obligations                             | https://www.cancer.gov/about-nci/budget/fact-book/data/obligations                            | Percent Share of Total NCI Dollars                                             | NCI-Chart_obligations-mechanism | [obligations-mechanism](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=f49281f6c98043a88828e9bf9b6dfe41&e=imXyL2) | YES    |
| Program Structure                                        | https://www.cancer.gov/about-nci/budget/fact-book/data/program-structure                      | Program Structure                                                              | NCI-Chart__program-structure    | [program-structure](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=7a9026be7dc6424b89fb6d9d1c47b135&e=CnIqRv)     | YES    |
| Extramural vs Intramural & RMS Funding                   | https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/extramural-intramural-rms | Extramural vs Intramural and RMS Funding                                       | NCI-Chart__rms-funding          | [rms-funding](https://nih.sharepoint.com/sites/NCI-OCPLPlatformSupport/_layouts/15/download.aspx?UniqueId=712ded2302c54f2c907e72c421eee871&e=Z7ryDI)           | YES    |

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
https://test-site.gov/about-nci/budget/fact-book/aids-funding.json?t=20230314_1

To retrieve updated data for chart on the [AIDS Funding History](https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/aids-funding) page
1. In Drupal CMS menu, hover over the Structure > Block Layout, and click on Custom block library
2. Enter associated File Name "aids-funding" from the table above into the "Block description" field and click on the "Apply" button to filter
3. For "aids-funding" under the "Operations" column, click on the "Edit" button
4. In the "Body" field, look for the HTML div block that contains the attribute "data-chart-revision", and update its value to match existing format "YYYYMMDD_revision-number" (e.g 20230314_1, 20230314_2, ...), and click on the "Save" button
5. Visit the [AIDS Funding History](https://www.cancer.gov/about-nci/budget/fact-book/historical-trends/aids-funding) page containing chart data just updated to see your changes


### CDEConfig
The Frontend Globals Config holds the chart data configuration for FactBook. It holds information for the base URL (where all related chart data files are located), and data type (which only currently supports `json` data types).

A snippet of the config showing FactBook's setup is below
```json
   "chartData": {
    "factBook": {
      "baseUrl": "/about-nci/budget/fact-book",
      "dataType": "json"
    }
   ```

To view the configuration
In Drupal CMS menu, hover over the Configuration > System, and click on Frontend Globals Config Editor
