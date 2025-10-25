# Feature Specification: Data Science Project Structure

**Feature Branch**: `001-data-science-structure`  
**Created**: 2025-10-25  
**Status**: Draft  
**Input**: User description: "Create a data science project with well separated folders for data ingestion, data cleaning, data analysis, LLM and Agentic components, and more. Base this on the provided readme."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Data Collection and Ingestion (Priority: P1)

As a data scientist, I need to collect data from multiple public sources (SingStat HES, HDB data, OneMap API, URA API) and store them in a standardized format so that I can perform consistent analysis on housing characteristics and family expenditures.

**Why this priority**: This is the foundation of the entire analysis pipeline. Without data collection, no other analysis can proceed. This provides immediate value by establishing a reproducible data collection workflow.

**Independent Test**: Can be fully tested by running the data ingestion scripts and verifying that raw data files are successfully downloaded and stored in the designated data/raw directory with proper metadata and timestamp information.

**Acceptance Scenarios**:

1. **Given** no existing data files, **When** the data ingestion script is executed, **Then** raw CSV files from data.gov.sg are downloaded and stored in data/raw/singstat/, data/raw/hdb/, and data/raw/nparks/ directories with creation timestamps
2. **Given** API credentials are configured, **When** the API data collection script runs, **Then** geospatial data from OneMap API and URA API are retrieved and saved in data/raw/api/ directory as JSON files
3. **Given** previously collected data exists, **When** the ingestion script runs again, **Then** the system checks for updates and only downloads new or modified datasets, maintaining version history

---

### User Story 2 - Data Cleaning and Preparation (Priority: P2)

As a data scientist, I need to clean, validate, and transform raw data from various sources into a unified format so that I can perform reliable analysis without data quality issues affecting my results.

**Why this priority**: Clean data is essential for valid analysis results. This story builds on P1 and provides an independently testable data preparation pipeline that transforms raw data into analysis-ready format.

**Independent Test**: Can be fully tested by feeding raw data files into the cleaning pipeline and validating that the output contains properly formatted, merged datasets with no missing critical values, standardized column names, and documented data transformations.

**Acceptance Scenarios**:

1. **Given** raw HES expenditure data with inconsistent formats, **When** the cleaning script processes the data, **Then** standardized expenditure data is produced with consistent column names, data types, and no duplicate records
2. **Given** geospatial data with missing coordinates, **When** the data validation step runs, **Then** records with missing critical fields are flagged, logged, and either imputed using documented methods or excluded with justification
3. **Given** datasets from different sources with overlapping information, **When** the merging process executes, **Then** a unified dataset is created by joining on planning area codes with clear documentation of merge keys and any data loss

---

### User Story 3 - Geospatial Feature Engineering (Priority: P3)

As a data scientist, I need to compute proximity-based features (distance to parks, schools, childcare centers) for each planning area so that I can analyze the relationship between neighborhood amenities and family expenditures.

**Why this priority**: This story creates unique analytical value by combining geospatial data with expenditure data. While dependent on cleaned data from P2, it provides independently testable feature engineering capabilities.

**Independent Test**: Can be fully tested by providing sample location coordinates and amenity data, then verifying that calculated distances are geometrically correct and feature columns are properly added to the dataset.

**Acceptance Scenarios**:

1. **Given** cleaned housing location data and park coordinates, **When** the distance calculation function runs, **Then** each planning area has computed distances to the nearest park, second-nearest park, and park density within 1km radius
2. **Given** school locations from OneMap API, **When** the amenity feature engineering script executes, **Then** features for number of schools within 1km, 2km, and 5km are added to the dataset for each planning area
3. **Given** multiple amenity types (parks, schools, childcare), **When** the composite amenity score is calculated, **Then** a weighted amenity accessibility index is created and validated against known high-amenity areas like Punggol

---

### User Story 4 - Statistical Analysis and Modeling (Priority: P4)

As a data scientist, I need to build regression models to predict family-oriented expenditures based on housing and amenity features so that I can identify which factors most significantly influence household spending patterns.

**Why this priority**: This is the core analytical deliverable. While it depends on prepared data and engineered features, it independently provides the statistical insights needed for policy recommendations.

**Independent Test**: Can be fully tested by training models on prepared datasets and validating that model outputs include interpretable coefficients, performance metrics (R², RMSE), and feature importance rankings.

**Acceptance Scenarios**:

1. **Given** a complete dataset with expenditure targets and housing/amenity features, **When** a linear regression model is trained, **Then** the model produces coefficients showing the impact of each amenity type on expenditure with statistical significance indicators
2. **Given** trained models, **When** cross-validation is performed, **Then** the system reports robust performance metrics across 5-fold splits with confidence intervals
3. **Given** multiple model types (linear regression, random forest), **When** model comparison is executed, **Then** a comparison report is generated showing performance trade-offs and recommending the most interpretable model for policy insights

---

### User Story 5 - LLM-Enhanced Insights Generation (Priority: P5)

As a policy analyst, I need AI-generated narrative summaries and scenario simulations based on the analysis results so that I can communicate findings effectively to stakeholders and explore "what-if" policy scenarios.

**Why this priority**: This enhances the presentation and accessibility of findings. It's independently valuable for stakeholder communication but builds on analysis results from P4.

**Independent Test**: Can be fully tested by providing sample analysis outputs to the LLM workflow and verifying that generated narratives are coherent, factually consistent with the data, and include actionable recommendations.

**Acceptance Scenarios**:

1. **Given** regression model outputs showing amenity impacts, **When** the LLM summary generation is triggered, **Then** a plain-language executive summary is produced explaining which amenities most influence family spending with supporting evidence from the model
2. **Given** identified low-amenity planning areas, **When** the scenario simulation prompt is provided, **Then** the LLM generates "what-if" predictions for how adding specific amenities (e.g., 2 parks) might change expenditure patterns in those areas
3. **Given** analysis findings, **When** the recommendation generation workflow runs, **Then** the system produces prioritized policy recommendations with justifications linked to specific data insights

---

### User Story 6 - Agentic Workflow Orchestration (Priority: P6)

As a research team member, I need an automated workflow that orchestrates data collection, cleaning, analysis, and reporting tasks with intelligent decision-making so that the analysis pipeline can run end-to-end with minimal manual intervention.

**Why this priority**: This provides automation and efficiency gains. While it ties together all previous stories, it's independently testable as a workflow orchestration system.

**Independent Test**: Can be fully tested by triggering the orchestration agent and verifying that it successfully executes each pipeline stage in sequence, handles errors gracefully, and produces a complete analysis report.

**Acceptance Scenarios**:

1. **Given** a configured orchestration agent, **When** the end-to-end pipeline is initiated, **Then** the agent executes data ingestion, cleaning, feature engineering, and modeling in proper sequence, logging progress at each stage
2. **Given** a failure in the data cleaning step, **When** the orchestration agent detects the error, **Then** the agent logs the error, attempts retry with exponential backoff, and notifies the user if unresolvable
3. **Given** updated source data becomes available, **When** the agent performs its scheduled check, **Then** the agent automatically triggers a re-run of the affected pipeline stages and updates analysis outputs

---

### Edge Cases

- What happens when OneMap API rate limits are reached during data collection? System must implement exponential backoff and queue remaining requests.
- How does the system handle planning areas with zero amenities? Special handling to avoid division-by-zero errors in feature engineering; document as data quality issues.
- What if HES data format changes between survey years? Version-aware parsers with validation checks and alerts for schema changes.
- How does the model behave with extreme outliers in expenditure data? Robust regression techniques and outlier detection with flagging for manual review.
- What happens when LLM API is unavailable? Graceful degradation to pre-generated templates and retry logic with user notification.

## Requirements *(mandatory)*

### Functional Requirements

**Project Structure & Organization**
- **FR-001**: System MUST provide a modular directory structure with clearly separated folders for data ingestion (src/ingestion/), data cleaning (src/cleaning/), data analysis (src/analysis/), LLM components (src/llm/), and agentic workflows (src/agents/)
- **FR-002**: System MUST maintain separate directories for raw data (data/raw/), interim processed data (data/interim/), and final analysis-ready data (data/processed/)
- **FR-003**: System MUST organize outputs into separate directories for models (models/), visualizations (outputs/visualizations/), and reports (outputs/reports/)

**Data Ingestion**
- **FR-004**: System MUST provide automated scripts to download CSV data from data.gov.sg for HES expenditure data, HDB housing data, and NParks facilities data
- **FR-005**: System MUST implement API clients for OneMap API (geospatial queries) and URA Data Service API (property data) with proper error handling and rate limiting
- **FR-006**: System MUST store all raw data with metadata including source URL, download timestamp, and data version identifiers
- **FR-007**: System MUST implement incremental data collection that checks for existing files and only downloads new or updated datasets

**Data Cleaning & Validation**
- **FR-008**: System MUST validate all incoming data against expected schemas (column names, data types, value ranges) and log validation errors
- **FR-009**: System MUST handle missing values through documented strategies (imputation, exclusion, or flagging) with clear logging of decisions
- **FR-010**: System MUST merge datasets from multiple sources using planning area codes as primary keys, documenting all merge operations and data loss
- **FR-011**: System MUST standardize column names, data types, and categorical values across all datasets
- **FR-012**: System MUST detect and flag duplicate records, outliers, and data quality issues with detailed logging

**Feature Engineering**
- **FR-013**: System MUST compute geospatial distance features (Euclidean distance to nearest amenities) using location coordinates from OneMap API
- **FR-014**: System MUST calculate amenity density features (count of amenities within 1km, 2km, 5km radius) for each planning area
- **FR-015**: System MUST create composite amenity scores combining multiple amenity types (parks, schools, childcare) with configurable weights
- **FR-016**: System MUST preserve data lineage by documenting all feature transformations and their parameters

**Statistical Analysis & Modeling**
- **FR-017**: System MUST implement regression models (linear regression, random forest) to predict family-oriented household expenditures based on housing and amenity features
- **FR-018**: System MUST perform cross-validation (minimum 5-fold) and report performance metrics including R², RMSE, MAE with confidence intervals
- **FR-019**: System MUST generate feature importance rankings and statistical significance indicators for model coefficients
- **FR-020**: System MUST save trained models with versioning and metadata (training date, hyperparameters, performance metrics)
- **FR-021**: System MUST provide model comparison functionality to evaluate multiple algorithms and recommend the most interpretable model

**LLM Integration**
- **FR-022**: System MUST integrate with LLM APIs (Hugging Face Inference API or local transformers models) for text generation capabilities
- **FR-023**: System MUST generate plain-language executive summaries of analysis findings based on model outputs
- **FR-024**: System MUST create "what-if" scenario simulations by prompting LLMs with model predictions and context about policy interventions
- **FR-025**: System MUST generate prioritized policy recommendations with justifications linked to specific data insights
- **FR-026**: System MUST implement LLM response validation to ensure factual consistency with analysis results

**Agentic Workflow Orchestration**
- **FR-027**: System MUST provide an orchestration agent that executes the full pipeline (ingestion → cleaning → analysis → reporting) in proper dependency order
- **FR-028**: System MUST implement error handling with retry logic (exponential backoff) and failure notifications
- **FR-029**: System MUST log all pipeline executions with timestamps, status, and detailed error messages
- **FR-030**: System MUST support scheduled execution checks for data updates and automatic pipeline re-runs when new data is detected
- **FR-031**: System MUST generate comprehensive analysis reports combining statistical outputs, visualizations, and LLM-generated narratives

**Documentation & Reproducibility**
- **FR-032**: Every function MUST include comprehensive docstrings specifying purpose, parameters (types and descriptions), return values, usage examples, and side effects (per constitution principle II)
- **FR-033**: System MUST provide README files in each major directory explaining the purpose, usage, and dependencies of modules
- **FR-034**: System MUST maintain a requirements.txt or environment.yml file specifying all Python dependencies with version numbers
- **FR-035**: System MUST document all data sources with URLs, access methods, and licensing information
- **FR-036**: System MUST set random seeds for all stochastic operations to ensure reproducibility

### Key Entities

- **Housing Data**: Represents housing characteristics for each planning area including flat types (1-room, 2-room, 3-room, 4-room, 5-room, executive), resale prices, household sizes, and location coordinates
- **Expenditure Data**: Represents household spending patterns aggregated by dwelling type and planning area, including education expenses, healthcare expenses, recreation expenses, and total family-oriented expenditures
- **Amenity Data**: Represents neighborhood facilities including parks (location, size), schools (primary, secondary), childcare centers, and other family-friendly amenities with geospatial coordinates
- **Population Demographics**: Represents demographic characteristics by planning area including household composition, age distribution, ethnicity, and fertility-related metrics
- **Analysis Results**: Represents outputs from statistical models including regression coefficients, feature importance scores, predictions, confidence intervals, and performance metrics
- **Generated Insights**: Represents LLM-generated content including narrative summaries, scenario simulations, policy recommendations, and visualization captions

## Success Criteria *(mandatory)*

### Measurable Outcomes

**Project Structure & Setup**
- **SC-001**: All required directories (src/, data/, models/, outputs/, tests/) are created with appropriate subdirectories and README files within 5 minutes of running the setup script
- **SC-002**: 100% of functions across all modules include complete docstrings with purpose, parameters, returns, and examples as verified by automated documentation checks

**Data Collection & Quality**
- **SC-003**: Data ingestion scripts successfully download and store data from at least 4 public sources (SingStat HES, HDB, NParks, OneMap API) with 95%+ success rate
- **SC-004**: Data cleaning pipeline processes raw data to produce analysis-ready datasets with less than 2% missing values in critical fields (expenditure, location)
- **SC-005**: Data validation identifies and logs 100% of schema violations and data quality issues without crashing the pipeline

**Feature Engineering & Analysis**
- **SC-006**: Geospatial feature engineering correctly computes distances for all planning areas (27 areas) within 2 minutes using vectorized operations
- **SC-007**: Regression models achieve R² > 0.60 when predicting family expenditures, demonstrating meaningful explanatory power
- **SC-008**: Cross-validation produces stable performance metrics (coefficient of variation < 15% across folds) indicating robust models

**LLM & Insights Generation**
- **SC-009**: LLM-generated executive summaries are factually consistent with analysis results in 90%+ of validation checks
- **SC-010**: Policy recommendations generated by LLM workflow include specific, actionable suggestions (e.g., "add 2 parks in Jurong West") in 100% of cases
- **SC-011**: "What-if" scenario simulations complete within 30 seconds and produce interpretable predictions for at least 5 different policy interventions

**Automation & Reliability**
- **SC-012**: Orchestration agent executes the full end-to-end pipeline (ingestion through reporting) without manual intervention in 80%+ of runs
- **SC-013**: Error handling successfully recovers from transient failures (API timeouts, network issues) via retry logic in 90%+ of error cases
- **SC-014**: Pipeline execution logs provide sufficient detail to diagnose failures within 5 minutes of reviewing log files

**Reproducibility & Documentation**
- **SC-015**: Complete analysis can be reproduced by a new team member following README instructions in under 1 hour (excluding data download time)
- **SC-016**: All stochastic operations (model training, data sampling) produce identical results when run with the same random seed
- **SC-017**: Every major component (ingestion, cleaning, analysis, LLM, agents) has a dedicated README with clear usage instructions and examples

**Business Value & Insights**
- **SC-018**: Analysis identifies at least 3 statistically significant amenity types that influence family expenditures (p < 0.05)
- **SC-019**: Generated reports highlight actionable insights for policymakers including specific under-served planning areas and recommended interventions
- **SC-020**: Visualizations clearly communicate relationships between amenities and expenditures, understandable by non-technical stakeholders as validated by user feedback

## Assumptions

- **Public data availability**: SingStat, HDB, NParks, and other data.gov.sg datasets remain publicly accessible and maintain current data formats
- **API stability**: OneMap API and URA Data Service API continue to provide free access with current endpoint structures and rate limits
- **Python environment**: Development will use Python 3.11+ with standard data science libraries (pandas, scikit-learn, geopandas, matplotlib) available via conda or pip
- **LLM access**: Either Hugging Face Inference API remains free for moderate usage or local transformer models can run on available hardware (8GB+ RAM recommended)
- **Data granularity**: Analysis will be conducted at planning area level (27 areas in Singapore) due to privacy restrictions on household-level data
- **Expenditure definition**: Family-oriented expenditures are defined as combined spending on education, healthcare, child recreation, and related categories as categorized in HES data
- **Geospatial calculations**: Euclidean distance is an acceptable approximation for amenity proximity given Singapore's small geographic area; network distance is not required
- **Model interpretability**: Linear regression and tree-based models are prioritized over deep learning for interpretability requirements in policy recommendations
- **Single language**: All code, documentation, and outputs will be in English; data labels may include Singapore-specific terms
- **Execution environment**: Pipeline can run on a standard laptop (16GB RAM) or cloud notebook environment (Google Colab, Jupyter) without requiring distributed computing

## Dependencies

- **External Data Sources**: SingStat HES data, HDB public housing data, NParks facilities data, OneMap API, URA Data Service API
- **Python Libraries**: pandas (data manipulation), numpy (numerical operations), scikit-learn (modeling), geopandas (geospatial), matplotlib/seaborn (visualization), requests (API calls), transformers (LLM), python-dotenv (configuration)
- **Development Tools**: Jupyter notebooks (exploratory analysis), pytest (testing), black/ruff (code formatting and linting per constitution)
- **Data Format Standards**: CSV for tabular data, JSON for API responses, GeoJSON for geospatial data
- **Existing Functions**: All new functionality must first check for existing reusable functions in the codebase before implementing new ones (per constitution principle I)

## Out of Scope

- **Real-time data streaming**: This analysis uses batch processing of publicly available datasets; real-time data ingestion is not required
- **Predictive modeling of TFR**: The project analyzes family expenditures, not fertility rates directly; TFR prediction is explicitly excluded
- **Housing demand forecasting**: Analysis focuses on expenditure patterns, not predicting number of housing applications or transactions
- **Individual household tracking**: All analysis is aggregated at planning area level; no individual household data or personal information
- **Interactive dashboards**: Deliverable is analytical reports and visualizations; web-based interactive dashboards are not in scope for initial implementation
- **Production deployment**: This is a research/analysis project; production-grade MLOps, monitoring, and deployment infrastructure are not required
- **Multi-language support**: Code and documentation in English only; no internationalization requirements
- **Advanced NLP**: LLM integration focuses on text generation for summaries and recommendations; advanced NLP tasks like sentiment analysis or entity extraction are not required
- **Distributed computing**: Pipeline designed for single-machine execution; Spark, Dask, or other distributed frameworks are not needed
- **Custom ML algorithms**: Use standard scikit-learn implementations; developing novel algorithms is out of scope

## Constraints

- **Data Privacy**: Must only use publicly available, aggregated data; no personally identifiable information (PII) or individual household records
- **API Rate Limits**: OneMap API and URA API have rate limits; data collection must implement respectful request spacing and caching
- **Computational Resources**: Pipeline must run on standard laptop hardware (16GB RAM, 4 cores) or free-tier cloud notebooks without requiring GPU
- **Open Source**: All code and dependencies must use open-source licenses; no paid APIs or proprietary software
- **Code Simplicity**: Per constitution principle III, code must prioritize clarity over cleverness; avoid overly complex implementations
- **Function Reuse**: Per constitution principle I, must search for and reuse existing functions before creating new ones
- **Documentation Mandate**: Per constitution principle II (NON-NEGOTIABLE), every function must have comprehensive docstrings
- **Singapore Context**: Analysis specific to Singapore's planning areas, housing types (HDB flats), and policy context; not generalizable to other countries without modification
- **Academic Timeline**: Project completion targeted within academic semester timeframe (approximately 12 weeks)
- **Presentation Format**: Final deliverable must include 12-minute presentation with clear visualizations and narrative suitable for policymakers
