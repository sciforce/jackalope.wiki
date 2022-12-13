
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