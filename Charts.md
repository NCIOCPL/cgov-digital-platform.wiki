## High-level notes on how charts are implemented on CancerGov

There are a small number of interactive charts on the [NCI Budget Fact Book sub-site](https://www.cancer.gov/about-nci/budget/fact-book). These charts are implemented via the [HighCharts](https://www.highcharts.com/) library.

* Charts are restricted to appear on only certain paths, restricted by a rules in [`docroot/profiles/custom/cgov_site/themes/custom/cgov/cgov_common/src/libraries/charts/rules.js`.](https://github.com/NCIOCPL/cgov-digital-platform/blob/develop/docroot/profiles/custom/cgov_site/themes/custom/cgov/cgov_common/src/libraries/charts/rules.js)
* Each chart must have a unique identifier. The identifier is placed in a Raw HTML block in the CMS' custom blocks library in the form:
  ```html
  <div style="min-width: 310px; height: 400px; margin: 0 auto;" id="UNIQUE_IDENTIFIER"></div>
  ```
  The block is inserted into the page where the chart is to appear.
* Each chart is created by a separate JavaScript file which is responsible for providing an `initChart` function which returns an object containing the chart's ID as well as the data to populate the chart.
* The existing library of charts can be found in [`docroot/profiles/custom/cgov_site/themes/custom/cgov/cgov_common/src/libraries/charts/library`](https://github.com/NCIOCPL/cgov-digital-platform/tree/develop/docroot/profiles/custom/cgov_site/themes/custom/cgov/cgov_common/src/libraries/charts/library)