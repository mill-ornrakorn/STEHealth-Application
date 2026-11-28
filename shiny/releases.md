<div style = "text-align: justify; margin-right: 60px; font-size: 16px">

## <span style="color:#735DFB"> **Releases** </span>

### **Version History**
<img width="40px" height="10px" src="Rectangle.svg">

<div class='box-white'>

- #### version 2.5
    ##### 28 November 2026
    - On the Upload Data page:
        - Shapefile upload now accepts a single **.zip** file, **GeoJSON** (.geojson/.json) and **GeoPackage** (.gpkg), in addition to the .shp/.dbf/.shx/.prj files.
        - Shapefile reading is more tolerant of incomplete or unusual files: a missing .shx file is rebuilt automatically, Thai text that is not UTF-8 is read as CP874/TIS-620, WGS84 (EPSG:4326) is assumed when the .prj file is missing but the coordinates look like longitude/latitude, and clear messages are shown when required files (e.g. .shp or .dbf) are missing.
        - Replaced the shapefile "area id" selector with **Shapefile column to match with CSV**: users now choose one shapefile column that matches either the CSV **area id** or the CSV **area name**. The application compares every shapefile column with both CSV columns and automatically selects the best match (preferring columns with unique values).
        - Area matching now ignores capital letters, extra or invisible spaces, and leading zeros (e.g., "01" is treated as "1").
        - Improved the **Area Match Status** box (shown under both the shapefile and CSV sections): it reports how many areas matched, which shapefile and CSV columns were paired, lists up to five areas not found in the shapefile, suggests the best-matching shapefile column when nothing matches, and warns when the selected shapefile column contains duplicated values. Added an expandable table, **See how every shapefile column matches**.
        - Clicking **Next** now checks the match for every data source, including the built-in sample datasets (previously skipped for sample data). If no area matches, a pop-up explains the problem and suggests a column to try; if fewer than 90% of the areas match, a warning is shown.
        - Updated the tooltips of **area id** and **area name** to explain their roles (unique identification, map labels, and fallback matching by name), and renamed the sample datasets in the dropdown to **(CARBayesdata)**, the R package the data come from.
    - On the Spatiotemporal Epidemiological Analysis page:
        - Fixed an issue where areas could be paired with the wrong neighborhood (adjacency) information when the CSV and the shapefile listed the areas in a different order. Areas are now matched to the shapefile by their values, using the same matching column as the Map Distribution page.
        - Area names and codes in the Association with Risk Factors map tooltips and in the downloaded result files are now joined with the same standardized matching, so they no longer go missing when the codes differ only by spaces or capitalization.
        - Updated the description of the Cluster Detection result to state the rule actually used: an area is classified as a **hotspot** when the posterior probability that its fitted number of cases exceeds 1 is above 0.95. Because this rule is applied to the fitted count rather than to the relative risk, hotspot status also depends on the size of the expected count. The text was updated in the Examples of Interpretation pop-up, the note under the hotspot map, and the Interpreting the Results section of the Manual page.

- #### version 2.4
    ##### 6 November 2026
    - On the Upload Data page:
        - Added the Area Match Status UI under the CSV Data File section, allowing users to easily verify matched areas.
    - On the Map Distribution page:
        - Replaced the previous `withProgress` loading bar with a minimal `withSpinner` animation from the `shinycssloaders` package. This resolves rendering delays where the map would appear to freeze, providing a much smoother user experience.
    - On the Manual page:
        - Completely redesigned the manual using a native `navlistPanel` layout instead of an embedded PDF iframe. This resolves critical browser security blocks (e.g., Microsoft Edge cross-origin iframe blocking on Hugging Face Spaces) and significantly improves readability.
        - Integrated `withMathJax` to properly render statistical formulas directly on the web page.
    - Deployment and dependencies:
        - Added the `shinycssloaders` package to the `Dockerfile`.
        - Implemented cache busting for `style.css` (using `?v=...`) to ensure the latest UI changes are immediately reflected upon deployment without requiring users to clear their browser cache.
        - Fixed CSS styling for the `navlistPanel` headers to ensure they appear as unclickable section titles rather than active tabs.


- #### version 2.3
    ##### 18 October 2026
    - On the Upload Data page:
        - Added a new sample dataset: **Thailand Suicide Attempt (77 provinces)**, along with its corresponding Data Dictionary.
    - On the Manual page:
        - Updated the application manual.
    - Deployment and dependencies:
        - Updated **R-INLA to version 26.08.07**.
        - Pinned the base image to `rocker/shiny:4.5.1` (R 4.5.1) so the R version stays consistent between builds.
        - R-INLA is now bundled in the repository and installed from the local file, instead of being downloaded during the build.

- #### version 2.2
    ##### 31 July 2026
    - On the Spatiotemporal Epidemiological Analysis page, in the Association with Risk Factors tab:
        - Added a second, separate **fixed-effect model**, computed alongside the existing per-area random-slope model, to estimate the **Overall (region-wide) relative risk** for each risk factor (a single RR shared across the whole study region, rather than one value per area).
        - Added an **Overall RR** section showing a table with RR (mean), 95% CI lower/upper, a **Significant** column (Yes/No, based on whether the 95% CI excludes RR = 1), and an **Interpretation** column giving a plain-language percentage change in risk per unit increase in the risk factor.
        - Added a "Model:" line above the Overall RR table stating which random effects the fixed-effect model is adjusted for; this now automatically reads "spatial & temporal random effects" or "spatial random effects" depending on whether the uploaded/selected dataset has a time dimension.
        - Added a dedicated **Area-level Significance** heading above the existing per-area significance summary table, and an **Overall RR** heading above the new table, so it is clear which of the two tables comes from which model.
        - Added tooltips explaining how the **Significant** and **Interpretation** columns are calculated, shown on hover next to each column header.
        - Improved number formatting in the Overall RR table: the number of decimal places shown for RR/CI values, and for the percentage change in the Interpretation column, now adjusts automatically so very small effect sizes remain distinguishable instead of all rounding to 1.000 or displaying misleading values like "-0.0%".
        - Fixed the sidebar panel not staying in view while scrolling through this tab: the sidebar (Filter/Export Result/Screenshot) is now sticky (stays pinned near the top of the screen), fixing an underlying CSS issue where shinydashboard/AdminLTE's default styling was silently blocking sticky positioning.

- #### version 2.1
    ##### 18 July 2026
    - On the Upload Data page:
        - Added support for uploading data files in Excel (.xlsx/.xls) format, in addition to CSV.
        - Added a **Data Summary** table shown after uploading the shapefile and the data file.
        - Changed **Use Sample Data** into a dropdown with three ready-to-use sample datasets: Pollution & Health Data 2007-2011 (from the CARBayesST R package), and Pollution & Health Data 2007 Only (for testing spatial-only models). Each dataset is labelled with a badge showing whether it supports Spatial-Temporal or Spatial-only models.
        - Added a **View Data Dictionary** button describing the columns of each sample dataset.
        - Added a **Download sample data (.csv)** button.
        - Moved the "area id" and "area name" dropdowns onto the same row for easier comparison.
    - On the Spatiotemporal Epidemiological Analysis page:
        - The application now automatically detects whether the uploaded data has more than one time point, and fits a **Spatial-Temporal model** or a **Spatial model** (spatial-only) accordingly, shown as a badge above the Model Results.
        - Added a **Model Results** section with a significance summary table (number of areas with a statistically significant local deviation, per risk factor).
        - Added a title above the Cluster Detection map.
        - On the Association with Risk Factors tab: added a title above the map showing which risk factor is displayed, and a legend explaining that a thick black outline marks a statistically significant area.
        - Fixed the map tooltip on the Association with Risk Factors tab, which was showing the area's raw id/code instead of its name.
        - Changed the downloadable result file on the Association with Risk Factors tab to a long/tidy format (one row per area per risk factor, with a constant set of columns regardless of how many risk factors are selected), and added the area name column.
        - Downloaded result files (Cluster Detection and Association with Risk Factors) are now named after the uploaded data file (or the sample dataset name), instead of a generic file name.
        - Updated the "Examples of Interpretation" pop-ups to clarify that the example shown uses the Thailand sample data, but the same interpretation rules apply to any dataset.
    - On the Help page:
        - Updated the description of the Association with Risk Factors model to reflect the relative risk (RR) and area-specific random slope approach.
        - Updated the Sample Data section to describe all three sample datasets.
        - Genericized the Shapefile/CSV file requirements, which are no longer Thailand-specific.


- #### version 2.0
    ##### 3 May 2026
    *This entry consolidates development from 28 April to 26 June 2026.* This version marks the application's transition from a desktop/portable R app to a fully hosted **cloud web application**, deployed via Docker on Hugging Face Spaces - the first time this project has been reachable as a regular website rather than a program run locally.
    - Added a **Dockerfile** to containerize the application (based on the rocker/shiny image, with R-INLA and the required geospatial system libraries installed at build time), enabling deployment to Hugging Face Spaces.
    - Migrated shapefile handling from the deprecated `rgdal` package to `sf` (`st_read`/`st_transform`), and added the `readxl`, `plotly`, and `DT` packages.
    - Removed the old desktop launcher script (`runShinyApp.R`) and standardized the application on a single `app.R` file, as expected by Shiny Server/cloud hosting.
    - Introduced a **Data Source** option on the Upload Data page, letting users choose between uploading their own shapefile/CSV or using **built-in sample data**, with column defaults filled in automatically for the sample dataset.
    - Added **menu locking**: sidebar navigation is greyed out and disabled until both the shapefile and data file have been successfully loaded, to prevent users from reaching a results page before an analysis is possible.
    - Reworked the Upload Data page into a clearer step-by-step layout (Data Source, Upload Shapefile, Upload CSV Data File), with inline tooltips/help popovers and a styled "Next" button that only activates once the data is ready.
    - Fixed data-joining bugs on the Association with Risk Factors tab, where map attributes were not always joined to the underlying data correctly.
    - Updated the README and in-app links (Manual, sample data download) to describe the new cloud deployment, replacing the old local/portable installation instructions.

</div>

<div class='box-white'>

- #### version 1.3.2
    ##### 24 February 2025
    - Fixed a bug on the Map Distribution page that caused incorrect data visualization.
    - Updated the About WebApp page with improved content clarity, refined descriptions, and enhanced readability to better communicate the purpose and functionality of the application.


- #### version 1.3.1
    ##### 23 January 2025
    - Added new error messages for plotting the map.
    

- #### version 1.3
    ##### 20 January 2025
    - On the Map Distribution Page:
        - Added a second map named Normalized Y Value Distribution Map to display data adjusted by user selection (e.g., population or expected value).
        - Edited the legend in all map plots.
        
    - On the Spatiotemporal Epidemiological Analysis Page, in the Association with Risk Factors Tab:
        - Changed the calculation method from percentage increase to relative risk (RR).
        - Highlighted areas with significant values on the map.
        - Edited the legend in all map plots.
        - Edited examples of interpretation.
        
    - On the Manual Page:
        - Edited the application Manual.


- #### version 1.2 
    ##### 29 July 2023
    - Added dropdown to select an expected value for data that contains this value.
    - Added new installation methods.
    - Edited details in application.
    - Edited the application manual.
    


- #### version 1.1 
    ##### 17 May 2023
    This version according to **the test task** and **the usability test** from 20 people (Group of people with experience in public health and group of people with experience in non-health (IT related)):
    - Added tooltip at dropdown in 'Upload Data' page.
    - Added calculate expected value.
    - Added 'fullscreen' button in all map.
    - Added select column to download option in 'Association with Risk Factors' tap.
    - Added download map option by pressing 'screenshot map' button.
    - Added 'Releases' page.
    - Added details about analysis in 'Upload Data' page.
    - Added details about in 'Manual' page.
    - Added details of model in 'Help' page.
    - Added examples of interpretation on 'Spatiotemporal Epidemiological Analysis' page.
    - Fixed manual is not displayed.
    - Changed UI style.
    - Changed the 'time period' filter from slider to dropdown.
    - Changed button and title color on these pages: Map Distribution and Spatiotemporal Epidemiological Analysis.
    - Edited the application manual.
    - Edited the variable name on 'Association with Risk Factors' tap from 'percent_increase_riskfactor' is 'riskfactor_percent_increase'. According to the usability test, some users are unable to choose their preferred risk factor. Because on the screen of variable names, not all of them are visible, only the word front.
    - Fixed bug of 'Download results' on 'Association with Risk Factors' tap that cannot be downloaded if less than 7 covariates are included.

- #### version 1.0  
    ##### 27 March 2023
    This version is **initial release**.

</div>