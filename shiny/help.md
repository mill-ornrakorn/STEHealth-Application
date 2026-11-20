<div style = "text-align: justify; margin-right: 60px; font-size: 16px">

## <span style="color:#735DFB"> **Help** </span>

<div class='box-white'>

###  **Structure**
<img width="40px" height="10px" src="Rectangle.svg">

<!--<div style = "width:40px; height:5px; background: #735DFB;"> </div>-->

<!-- ใส่ว่าเว็บมีกี่หน้า และอธิยบายแต่ละหน้าคืออะไรอย่างละเอียด -->
The application consists of eight pages:

**1.Home page**

&emsp;&emsp;The home page is the first page of the  application, explaining what this  app does. On this page, there are two buttons: "Get Started" and "How to use?". The "Get Started" button can go to the "upload data" page. The "How to use?" button can go to the "Manual" page, which explains how to use the  application in a format that is easier to understand than the "help" page and also have a demonstration of how to use  application.

**2.Upload data page**

&emsp;&emsp;The "upload data" page allows users to upload data to be analyzed. This page consists of two sections: 

**2.1 Input Data**  
&emsp;&emsp; The input data section includes sections to upload a shapefile and a csv file (health outcome) then the user has to select the columns from the dropdown menus for further analysis. 

 &emsp;&emsp; **> Shapefile**

&emsp;&emsp; Users can upload their own shapefile for any region (not limited to Thailand), or use one of the built-in sample datasets (see **Sample Data** below). Upload the **.shp, .dbf, .shx, and .prj** files together (or a single **.zip** file containing them). Then, select **one matching column** (either an area ID or an area name) that shares the same values with either the **area id** or **area name** column in your CSV file. The app will automatically detect the best match and display a status box so you can double-check that all areas are matched correctly.

&emsp;&emsp;**> CSV file**

&emsp;&emsp;The user can upload one data file in **CSV or Excel (.xlsx/.xls)** format, which must contain: 

&emsp;&emsp;1. area id (a unique code identifying each area - does not need to be numeric or start at 1). 

&emsp;&emsp;2. area name (a descriptive name for each area, used as the label on the maps) 

&emsp;&emsp;3. cases (outcomes) 

&emsp;&emsp;4. time point

&emsp;&emsp;5. population


&emsp;&emsp;&emsp;&emsp; **- Select Expected Value (Optional)**

&emsp;&emsp;&emsp;&emsp; The expected value is number of outcomes in the provided area and period which may vary due to the types of diseases.

&emsp;&emsp;&emsp;&emsp; If the CSV file lacks an expected value column, the calculation will use the 'cases' and 'population' columns to derive an expected value. The expected value will be calculated using the following formula.
      
  $$\text{Expected Value} = \frac{\sum(\text{cases})}{\sum(\text{population})} \times \text{population}$$
      
&emsp;&emsp;&emsp;&emsp; If the CSV file has an expected value column, the user can choose the expected value column using a dropdown, and this value will be used in the calculation.

&emsp;&emsp; **> Use Sample Data**

&emsp;&emsp; Instead of uploading your own files, users can select **Use Sample Data** and pick one of three ready-to-use sample datasets from a dropdown: **Thailand Suicide Mortality 2011-2021** (77 provinces, spatial-temporal), **Pollution & Health Data 2007-2011** (271 areas, spatial-temporal, from the CARBayesST R package), and **Pollution & Health Data, 2007 Only** (271 areas, a single year, intended for testing spatial-only models). Each option in the dropdown is labelled with a badge showing whether it supports **Spatial-Temporal** or **Spatial only** models. Click **View Data Dictionary** to see the column names and descriptions for each sample dataset, or **Download sample data (.csv)** to download the raw file for the dataset currently selected.


**2.2 Preview Input Data**

&emsp;&emsp; The preview input data section can preview input data where users uploaded all data. Once the data has been successfully uploaded, users can view the analysis results on the "spatiotemporal epidemiological analysis" page.

**3.Map Distribution**

&emsp;&emsp;The Map Distribution displays an interactive distribution map of the user uploaded shapefile and csv file on the Upload data page using case column to plot. Users can visualize and select filters including time period and color scheme.

**4.Spatiotemporal epidemiological analysis page**

&emsp;&emsp;The "spatiotemporal epidemiological analysis" page is the page that occurs result after the user has successfully uploaded the data on the "upload data" page. This page includes two taps: Cluster Detection, and Association with Risk Factors.

&emsp;&emsp;The application automatically detects whether the uploaded data has more than one time point. If it does, a **Spatio-Temporal model** badge is shown and the model includes a temporal (random walk) random effect in addition to the spatial (BYM) random effect. If the data has only a single time point (e.g. the "Pollution & Health Data, 2007 Only" sample dataset), a **Spatial model** badge is shown instead and only the spatial random effect is fitted.

<!--* **Model Setting** -->

**4.1 Cluster Detection Tap**

&emsp;&emsp;Cluster detection is an important tool for identifying areas of high risk and developing hypotheses about health outcomes [[1]](https://doi.org/10.1186/1476-072X-6-13). Cluster detection used to compute probabilities that the risk in an area exceeds certain thresholds can be done using the posterior probability distributions [[2]](http://www.jstor.org/stable/3085830). This probability of exceedance can then be used to decide whether an area should be hot-spot [[3]](https://doi.org/10.1289%2Fehp.6740). The Cluster detection Tab displays a hotspot area map of the data.

  - **Details of the model**
    
    This application perform cluster detection in spatiotemporal epidemiological analysis section using Bayesian spatiotemporal model. Let $y_{it}$ be raw death counts for location $i$ and time $t$ which are a more common outcome of Bayesian disease mapping is modeled as an combination of intercept, and random effects.

    $$y_{it} \sim Poisson(E_{it}\rho_{it}), \\ log(\rho_{it}) = \alpha + \eta_{it}$$

    The space-time random effects in the model describe variation due to location and time.  The spatial effect is spatially structured effect called BYM. It is spatial effects combined unstructured spatial effect and spatially structured effect which can be expressed as;

    $$u_i |u_{-i}  \sim Normal(\mu_i + \frac{1}{N_i}\sum_{j=1}^{n} a_{ij}(u_j-\mu_j),s_{1}^{2}) + u_i\sim iid \ Normal(0,\ σ^{2})$$

    The temporal effect is structured effect called random walk prior of order 1 which can be written as;

    $$γ_t |γ_{t-1} \sim Normal(γ_{t-1},\ σ^{2}) $$

    The prior distribution of space-time interaction  depends on the spatial and temporal main effects which are assumed to interact. The model is interaction type I which unstructured spatial and temporal effects interact to each other.


**4.2 Association with Risk Factors Tap**

 &emsp;&emsp;This tab shows the **relative risk (RR)** of a health outcome associated with a one-unit increase in a risk factor, estimated separately for each area. A value of RR = 1 means no association: RR > 1 means the outcome is expected to increase as the risk factor increases, and RR < 1 means the outcome is expected to decrease. The map also shows whether this relationship is **statistically significant** for each area (a thick black outline indicates a significant area; a thin grey outline indicates a non-significant area). The association Tab displays an association between risk factors and case outcomes.

&emsp;&emsp;From this analysis, the coefficient of the risk factor obtained from the fitted model is on the log scale, so it is exponentiated to obtain the relative risk: $RR = \exp(\text{coefficient})$. The percent change in the outcome per one-unit increase in the risk factor can then be obtained as $(RR - 1) \times 100\%$.

  - **Details of the model**

    Association with risk factors is performed in spatiotemporal epidemiological analysis section using Bayesian spatiotemporal model. Let  $y_{it}$ be raw death counts for location $i$ and time $t$ which are a more common outcome of Bayesian disease mapping is modeled as an combination of intercept, an area-specific random slope per risk factor, and random effects.
    
    $$y_{it} \sim Poisson(E_{it}\rho_{it}), \\ log(\rho_{it}) = \alpha + \sum_{m}^{M} b_{m,i} \ x_{mit} + \eta_{it}$$

    Here $b_{m,i}$ is a random slope for risk factor $m$ that is estimated **separately for each area $i$** (modeled as $b_{m,i} \sim iid \ Normal(0, \tau_m^{2})$), rather than a single fixed effect shared by every area. This is why the relative risk map shows a different value for each area rather than one overall number for the whole study region. The risk factor association is modeled on the multiplicative scale. Conditioned on the random effect terms and other fixed effects constant. The space-time random effects in the model describe variation due to location and time.  The details of spatial effect, temporal effect and space-time interaction in this model can be found on *"4.1 Cluster Detection Tap in Details of the model"*

**5.About application**

&emsp;&emsp; The "about application" page is a page that describes the background, purpose, developer, advisor, and references of the  application.


**6.Manual page** 

&emsp;&emsp;  The "Manual" page explains how to use the application as a pdf book.

**7.Help page**

&emsp;&emsp; The "help" page is a page that describes structure of each page, dependencies, and data used for case study of the  application.


**8.Releases page**

&emsp;&emsp;  The "Releases" page is a page that describes version history of application.

</div>



</div>