<!--
Sync Impact Report:
Version change: [NEW] → 1.0.0
Modified principles: All principles created from template
Added sections: Data Science Standards, Code Review Process  
Removed sections: None
Templates requiring updates: 
  ✅ Updated constitution template
  ⚠ Pending: plan-template.md, spec-template.md, tasks-template.md may need alignment
Follow-up TODOs: None - all placeholders filled
-->

# IS5126 Data Science Project Constitution

## Core Principles

### I. Function Reuse First
Before creating any new function, developers MUST search for existing functions that perform the same or similar operations. New functions shall only be created when no suitable existing function can be found or reasonably adapted. This principle ensures code maintainability and reduces redundancy.

**Rationale**: Prevents code duplication and maintains a clean, organized codebase where each function has a single, clear purpose.

### II. Clear Documentation (NON-NEGOTIABLE)
Every function MUST include comprehensive docstrings that specify: purpose, parameters (types and descriptions), return values (types and descriptions), usage examples, and any side effects or exceptions. Documentation shall be written for both technical and non-technical stakeholders.

**Rationale**: Data science projects require clear communication of methodologies and results to diverse audiences including researchers, stakeholders, and future maintainers.

### III. Simplicity and Readability
Code MUST prioritize clarity over cleverness. Functions shall be concise but not at the expense of readability. Variable names shall be descriptive. Complex operations shall be broken into smaller, well-named functions. Avoid verbose implementations that obscure the core logic.

**Rationale**: Data science workflows are often iterative and collaborative, requiring code that can be quickly understood and modified by different team members.

### IV. Data Pipeline Integrity  
All data processing functions MUST handle edge cases gracefully and validate input data. Functions shall fail fast with clear error messages when invalid data is encountered. Data transformations shall preserve data lineage and be reversible where possible.

**Rationale**: Data quality is fundamental to reliable analysis results and reproducible research outcomes.

### V. Modular Design
Each function shall have a single, well-defined responsibility. Data processing workflows shall be composed of small, testable functions that can be easily combined. Avoid monolithic functions that perform multiple unrelated operations.

**Rationale**: Enables easier testing, debugging, and maintenance of complex data science workflows.

## Data Science Standards

**Data Format Consistency**: All data exchange between functions shall use standardized formats (pandas DataFrames for tabular data, consistent JSON schemas for metadata). Functions shall include input/output format specifications in their documentation.

**Reproducibility Requirements**: All data processing steps must be deterministic and reproducible. Random seeds shall be set where applicable. Version dependencies shall be clearly documented.

**Performance Guidelines**: Functions shall be optimized for the expected data scale. Memory usage shall be considered for large datasets. Vectorized operations shall be preferred over loops where possible.

## Code Review Process

**Peer Review**: All new functions and significant modifications require review by at least one other team member. Reviews shall verify adherence to documentation standards and function reuse principles.

**Testing Requirements**: Functions shall include unit tests demonstrating expected behavior with sample data. Integration tests shall be provided for data pipeline components.

**Documentation Review**: All function documentation shall be reviewed for clarity and completeness before merging.

## Governance

This constitution supersedes all other coding practices within the project. All code contributions must demonstrate compliance with these principles. When principles conflict, Function Reuse First and Clear Documentation take precedence as they are fundamental to maintainable data science projects.

**Amendment Process**: Constitution amendments require team consensus and documentation of rationale. Changes shall be versioned and propagated to all project templates and guidelines.

**Compliance Review**: Regular code audits shall verify adherence to these principles. Non-compliance shall be addressed through refactoring or documentation updates.

**Version**: 1.0.0 | **Ratified**: 2025-10-25 | **Last Amended**: 2025-10-25
