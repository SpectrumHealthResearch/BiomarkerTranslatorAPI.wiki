- Relational data model - six tables
    1. Biomarker records
    1. Biomarkers (molecular entity)
    1. Diseases
    1. Patients
    1. Drugs
    1. Evidence
- All tables link by record_id field
- Four API endpoints: drug, disease, patient, and biomarker
- Flask RESTful API pulls data from RDBMS and returns JSON with biomarker information
  related to query term
- We will build on this framework to meet specifications by adding features
  and refactoring output

## Schema

![Current Schema](https://github.com/SpectrumHealthResearch/BiomarkerTranslatorAPI/blob/database/assets/datamodel_3-13-2020.svg)
