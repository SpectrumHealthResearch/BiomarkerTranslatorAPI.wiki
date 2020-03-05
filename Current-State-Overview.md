- Relational data model - three tables
    1. Drugs
    2. Diseases
    3. Genes
- Bridge tables link records and represent edges between nodes with many-to-many relationships
- Three endpoints: drug, disease, and biomarker
- Flask RESTful API pulls data from RDBMS and returns list of drug, disease, or
  biomarker identifiers with any relationship to the search term
- We will build on this framework to meet specifications by adding features
  and refactoring output

## Schema

**TODO: Add ER Diagram**
