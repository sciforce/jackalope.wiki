# Jackalope
## Introduction
You are looking at **Jackalope**, the open-source tool for enabling 
support for SNOMED CT-style post-coordinated expressions during ETL 
conversion of source EMR data into OMOP CDM format. Jackalope is developed
and supported by Sciforce for the benefit of open science and the OHDSI community.

Scroll to the bottom of this document for API reference.

### Read more:
* [Sciforce](https://sciforce.solutions/industries/medtech)
* [OHDSI](https://www.ohdsi.org/)
* [Jackalope presentation](https://www.ohdsi.org/2022showcase-41/)

# Background
SNOMED CT is a large, complex, and highly structured ontology. It also 
features a syntax for expressing complex clinical using post-coordinated 
expressions, meaning coordinated use of multiple SNOMED CT concepts to 
represent a single complex idea.

The OMOP Common Data Model (CDM) is a standard for representing observational
clinical data, also featuring a rich ecosystem of tools for research. SNOMED CT
forms a centerpiece of the CDM, being used as the primary Standard coding system 
for many concept Domains. 

However, the CDM does not support the use of SNOMED CT post-coordinated 
expressions. Or, rather, it used to not support them, until the Jackalope 
came along. Now, it is possible to build custom standard representation for any
source concept by representing it as a SNOMED CT post-coordinated expression. 
Jackalope will build an extension of SNOMED CT hierarchy inside a deployed OMOP CDM 
instance, allowing for full use of OMOP CDM tools.


### Read more:
* [Post-coordinated expression syntax](https://www.snomed.org/news-and-events/articles/snomed-ct-compositional-grammar-specification)
* [Classical OMOP ETL process](https://ohdsi.github.io/TheBookOfOhdsi/ExtractTransformLoad.html#step-2-create-the-code-mappings)


## Running Jackalope
Jackalope can be run in two ways:
 * As a tool which will evaluate expressions from a single CSV file and exit.
 * As a background service, responding to REST API requests.

### Running as a tool
To run Jackalope as a tool, run `$ python main.py %FILENAME%` in the root directory of the repository.
This will evaluate all expressions in the file and load the changes to the database.

`%FILENAME%` must be a path to a UTF-8 encoded, comma-delimited, .CSV file. Example file can be found
in `use_cases_icd.csv` in the root directory of the repository.

File should have thefollowing structure:

| Column name                 | Description                                                                                                 | Optional |
|-----------------------------|-------------------------------------------------------------------------------------------------------------|----------|
| vocabulary_id               | Vocabulary ID of the source concept. Defaults to "SciForce". **Must** have an entry present in `VOCABULARY` | Yes      |
| concept_code                | Concept code of the source concept.                                                                         | No       |
| concept_name                | Concept name of the source concept. Will also be used for the new standard concept                          | No       |
| concept_class_id            | Concept class ID of the source concept. Defaults to "Clinical Finding"                                      | Yes      |
| domain_id                   | Domain ID of the source concept. Defaults to "Condition". For concept set purposes will not matter.         | Yes      |
| post_coordinated_expression | Post-coordinated expression to be evaluated. Must be in Compositional Grammar syntax*                       | No       |

*-Subexpressions are not currently supported.

Found parents and changes to the database will be printed to the console during the run.

### Running as a service

To run Jackalope as a service, run `$ python main.py` in the root directory of the repository.
This will start a server on the specified port and host, which will respond to REST API requests.
The server is not intended as a full replacement for an SQL client, and can only make changes in 
line with the post-coordinated expression evaluation. `rest_client/client.py` can be referred to as
an example of how to use the API.

# API Specification
Default endpoint is http://localhost:52252/jackalope/v1.0/

## GET 
### get/version/
Returns the version of the server, concept_code hasher, and SNOMED US in both RF2 and database backend.
```json
{
    "app": "0.2-ALPHA",
    "hasher": "1ALPHA",
    "snomed_omop": "2021-09-01",
    "snomed_rf2": "2021-09-01"
}
```

### get/concept_info?concept_id=`%CONCEPT_ID%`
Returns information about a concept in the database having unique id equal to `%CONCEPT_ID%`. 
This is a convenience tool, it does not provide information about relationships, synonyms or hierarchy. 
```json
{
    "concept_id": 123456,
    "concept_code": "123456789",
    "concept_name": "Some concept",
    "vocabulary_id": "SNOMED",
    "domain_id": "Condition",
    "concept_class_id": "Clinical Finding",
    "standard_concept": "S"
}
```

## POST
### add/vocabulary/
Requires a data package in JSON format. Adds a new custom vocabulary to the database. 
Must be run prior to adding new concept to said vocabulary. 
```json
{
    "vocabulary_id": "SciForce",
    "vocabulary_name": "SciForce Ukraine",
    "vocabulary_reference": "https://sciforce.solutions/industries/medtech",
    "vocabulary_version": "2021-09-01"
}
```

### add/source_concept
Requires a data package in JSON format. Adds a new source non-standard concept to the database.
```json
{
    "concept_code": "123456789",
    "concept_name": "Some concept",
    "vocabulary_id": "SciForce",
    "concept_class_id": "Clinical Finding",
    "domain_id": "Condition"
}
```

Returns a data package in JSON format. Contains the concept_id of the newly created concept.
Value of concept_id will be in conventionally designated "manual" space (>2,000,000,000).
```json
{
    "concept_id": 2123456789
}
```

### add/pce
Requires a data package in JSON format. 
Evaluates a post-coordinated expressions, and adds relevant changes affecting the source concept.
**Will not deprecate or overwrite existing relations**
```json
{
    "source_id": 2123456789,
    "post_coordinated_expression": "74580009: {405816004 =  25723000, 260686004 = 129404003}"
}
```

Returns a data package in JSON format describing changes in the database.

#### Option 1: Mapped to an existing concept(s) or previously evaluated expression
```json
{
    "mapped_concepts": [123456]
}
```

#### Option 2: Mapped to a new synthetic concept inside SNOMED hierarchy
Assigns concept_id in designated "synthetic" space 
(1,000,000,000<concept_id<2,000,000,000). Not yet an established convention. Any number of
matching parents can be created.
```json
{
    "parent_concepts": [123456, 78910, 11121314],
    "concept_id": 123456789,
    "concept_code": "e7bc867c5d56acdf0fa0ff4b291d85137c375142234f580a68"
}
```

The value of concept_code is 25-bit BLAKE2b hash of the cannonical normal form of the post-coordinated expression.
It is guaranteed to be shared with all semantically synonymous expressions.

## DELETE
### delete/mapping?concept_id=`%CONCEPT_ID%`

Removes all mapping relationships, `CONCEPT_ANCESTOR` entries and contents of `STANDARD_CONCEPT` field for the concept.
Returns a boolean value indicating if any changes were made. It is recommended to access
this endpoint before building a new mapping for the concept, as it is not done automatically.
```json
{
  "changes_made": true
}
```

### delete/vocabulary?vocabulary_id=`%VOCABULARY_ID%`
Removes all entries in all tables related to the vocabulary. Returns empty JSON object.