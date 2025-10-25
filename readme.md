### Project Use Case: Analyzing the Influence of Housing Characteristics and Neighborhood Amenities on Family-Oriented Household Expenditures in Singapore

#### Overview and Problem Formulation
Singapore faces challenges with a declining Total Fertility Rate (TFR), which stood at 0.97 in 2024 according to SingStat data, influenced by factors like high living costs and urban pressures. While directly predicting TFR is avoided, this project focuses on a related aspect: how housing features (e.g., flat type, size) and neighborhood amenities (e.g., proximity to parks, schools, childcare centers) impact family-oriented household expenditures (e.g., on education, healthcare, and recreation). This provides insights into household priorities for child-rearing support, which indirectly ties to fertility decisions and housing demand dynamics—families may seek larger or better-located homes to accommodate growing needs, but the analysis emphasizes spending patterns rather than demand volume.

The business problem addresses policymakers (e.g., HDB, Ministry of Social and Family Development) and real estate developers: How can urban planning optimize amenities to encourage family investments, potentially alleviating cost barriers to larger families? We use publicly available data to model these relationships, revealing novel insights like amenity-driven spending disparities across planning areas.

**Hypothesis**: Households in housing areas with greater access to family-friendly amenities (e.g., parks and schools within 1km) exhibit higher family-oriented expenditures, as these reduce logistical burdens and enhance quality of life, even after controlling for income and flat size. This could highlight under-served areas where amenity improvements might boost family support.

**Objective Function**: The target variable (objective function in modeling) is the average monthly family-oriented household expenditure per member (in SGD), aggregated from categories like education, healthcare, and child-related recreation. This is not a direct TFR or housing demand proxy (e.g., not number of housing applications or birth counts), but a spending metric derived from survey data, modeled as a regression problem to predict and optimize based on housing/amenity features.

**Data Sources and Enhancement with Free APIs/Databases**:
- **Public Datasets**:
  - SingStat Household Expenditure Survey (HES) 2023: Provides detailed expenditure data by dwelling type, goods/services (e.g., education, health), and demographics. Available as CSV from data.gov.sg (e.g., "Average Monthly Household Expenditure Per Household Member Among Resident Households by Type of Goods and Services and Type of Dwelling").
  - SingStat Births and Fertility Rates: For contextual demographic overlays (e.g., household size by area), CSV from data.gov.sg (e.g., "Births And Fertility Rates, Annual").
  - HDB Public Housing Data: Flat types, resale transactions, and locations from data.gov.sg (e.g., "HDB Households by Ethnic Group and Flat Type").
  - National Population Health Survey (NPHS) Aggregates: While full datasets aren't directly downloadable, key tables from the 2022 report (PDF) on lifestyle and health spending can be extracted/manually tabulated for proxies; combined with HES for well-being-linked expenditures.
  - NParks Park Facilities: CSV from data.gov.sg for green space locations.

- **Free APIs for Enhancement**:
  - **OneMap API** (from onemap.gov.sg): For geospatial queries. Use the Population Query endpoint to fetch demographic data (e.g., household size, age groups) by planning area/subzone. Combine with Search/Reverse Geocode for amenity distances (e.g., query schools, parks via thematic layers). Free, no key needed for basic use; enhances by calculating proximity features (e.g., distance to nearest childcare via code).
  - **SingStat Data API** (from tablebuilder.singstat.gov.sg): Retrieves JSON/CSV for time-series data like expenditures and population. Use for dynamic pulls of latest household stats; free, supports queries like "household expenditure by dwelling type."
  - **URA Data Service APIs** (from developer.tech.gov.sg): For property data like vacancies and supply by area; free with registration, enhances housing context (e.g., availability in amenity-rich zones).
  - No additional paid APIs; all are government-provided and free. For geospatial processing, use code execution with libraries like geopandas (available in the environment) to compute features.

**Generative AI Integration**:
- Use LLMs (e.g., via free Hugging Face Inference API or simulated in Jupyter with local models like those from transformers library) for:
  - Feature generation: Analyze textual descriptions of neighborhoods (from OneMap thematic data) to create sentiment-based features (e.g., "family-friendly score" from amenity lists).
  - Workflow enhancement: Combine traditional regression with LLM-generated scenarios, e.g., prompt an LLM to produce policy recommendations like "In a low-amenity area like Jurong, adding 2 parks could increase family expenditures by 15% based on model predictions."
  - Unique outputs: Generate narrative summaries or visualizations captions, improving user experience for policymakers (e.g., "What-if" simulations for amenity additions).

**Methodology Outline**:
- Data Collection: Download CSVs from data.gov.sg/SingStat; query APIs for real-time geospatial/demographic data.
- Preparation: Merge datasets by planning area; handle missing values (e.g., impute amenity distances); use code to compute features like Euclidean distance to amenities.
- Analysis: Regression models (e.g., linear, random forest via scikit-learn) to predict expenditure; robustness checks with cross-validation.
- Insights: Identify high-impact amenities; GenAI for recommendation generation.

This use case uses only public data/APIs, ensures reproducibility, and focuses on insightful analysis over metrics.

#### Mapping to Project Requirements and Rubrics
The project fulfills each rubric criterion as follows, with descriptions of how the use case addresses them:

1. **The Novelty and Value of Your Application (20%)**
   - **How is the focal question or problem rooted from current practice or belief?**: The question stems from Singapore's national priority to address low TFR (0.97 in 2024) and housing pressures, as per government reports (e.g., Marriage and Parenthood Trends from population.gov.sg). Current beliefs assume cost is the main barrier, but our analysis roots it in amenity access, using data to challenge or refine policies like HDB's family-friendly planning.
   - **Why is your solution superior to existing approaches?**: Existing studies (e.g., hedonic models on housing prices) focus on economic value; ours integrates geospatial amenities with expenditure data for actionable, family-focused insights, superior for policy simulation via GenAI.
   - **What is the novelty of the data collected or the way you combine or segment the datasets?**: Novel combination of HES expenditure data with OneMap geospatial amenities and population queries, segmented by planning areas (e.g., Central vs. Outer regions) to reveal spatial disparities not covered in aggregate reports.
   - **What is the novelty of the way you applied the methods on the dataset?**: Apply geospatial feature engineering (e.g., buffer zones around amenities) combined with LLM-assisted interpretation, going beyond standard regression to simulate scenarios.
   - **Was any Generative AI / LLM-based workflow integrated to create unique outputs or insights that significantly improved the analysis or user experience?**: Yes, LLM generates personalized policy scenarios and summaries, enhancing interpretability and practical value (e.g., interactive recommendations for HDB planners).

2. **The Attention to Details on the Data Collection and Exploration (10%)**
   - **How was the data collected? How was it sampled?**: Data from government portals (data.gov.sg, SingStat) via downloads/APIs; HES is a quinquennial sample survey of ~10,000 households, stratified by dwelling type/geography for representativeness.
   - **What method or technique was used for collecting, preparing, exploring, and visualising the data?**: API queries (OneMap for locations, SingStat for tables); preparation via pandas for merging/cleaning; exploration with matplotlib visualizations (e.g., heatmaps of amenities vs. expenditures); GenAI for exploratory summaries.
   - **How was the data handled? Any issues with missing data and combining datasets?**: Missing amenities imputed via nearest-neighbor; combined via common keys (planning area codes); address biases like urban sampling skews by weighting.
   - **How large is the dataset?**: ~5,000-10,000 rows from HES (household-level aggregates), augmented with 27 planning areas' demographics from OneMap.

3. **The Validity of Your Methods (30%)**
   - **To what extent did you consider alternative factors and hypotheses in your analysis?**: Test alternatives like income dominance over amenities; include controls for ethnicity, age (from population data); hypothesis testing via A/B splits (e.g., high vs. low-density areas).
   - **How robust is your analysis? Can it maintain validity under varying conditions?**: Use cross-validation, sensitivity analysis (e.g., varying distance thresholds); validate on subsets (e.g., pre/post-COVID data if available).
   - **Model choice should be justified by the question and constraints, not by chasing marginal metric gains.**: Regression chosen for interpretability (coefficients show amenity impact); constraints like aggregated data justify avoiding complex DL; focus on insights, not RMSE.

4. **The Coherence of Interpretation and Conclusions (20%)**
   - **Could the estimators be interpreted in a meaningful way?**: Yes, e.g., "A 1km closer park increases expenditure by SGD 50/month, suggesting better family support."
   - **Reason to believe the validity of analysis results? Will this work on a new data sample? What was the scope of the analysis?**: Validated against known trends (e.g., higher spending in green areas like Punggol); generalizable via representative sampling; scope limited to resident households, 2018-2023 data.
   - **What kind of selection bias may exist?**: Urban bias in surveys; mitigated by stratification and discussion in report.
   - **What was the managerial insights and business value of the analysis?**: Insights: Prioritize amenities in outer estates to boost family spending; value: Informs HDB policy for SGD billions in development, potentially supporting TFR initiatives.

5. **The Quality of the Presentation and Report (20%)**
   - **Was the question or problem well motivated and highlighted in a clear fashion?**: Report starts with TFR/housing context, clearly stating hypothesis/objective.
   - **Was the presentation concise and coherent on selected methods in a logical way?**: 12-min structure: Problem (2 min), Data/Methods (4 min), Results/Insights (4 min), Recommendations (2 min); logical flow with visuals.
   - **Did the report highlight key findings and contributions?**: Yes, executive summary with bullet-point findings; contributions like GenAI workflow.
   - **Was the information and analysis presented in a clear manner, with an engaging narrative or surprising findings?**: Narrative around "hidden amenity gaps" in mature estates; engaging with GenAI-generated stories (e.g., "A family's day in an optimized neighborhood").
   - **Was it easy to digest the results with proper visualization, tables, and explanations?**: Use tables for comparisons (e.g., expenditure by area), maps via matplotlib/folium, clear explanations.
   - **How well were references organized and connected to the analysis?**: APA-style references; each data source linked to specific analysis steps.