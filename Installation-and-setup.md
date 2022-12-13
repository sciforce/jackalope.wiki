# Setup
## Prerequisites
Jackalope is written in Python 3.10. It requires an installed Python interpreter and ANTLR4 
runtime to run. It is recommended to use a virtual environment for running Jackalope. All 
required dependencies are listed in `requirements.txt` file.

Jackalope also requires source RF2 files for SNOMED CT. Using matching version of SNOMED CT US
is strongly recommended for compatibility, but not enforced. Check the `VOCABULARY.VOCAULARY_VERSION`
for `vocabulary_id = 'SNOMED'` in your OMOP CDM instance to find out which version of SNOMED CT US to download.

Jackalope can be run on any system and device, but having at least 8 Gb of free RAM is recommended.
For installation, simply download or clone the repository and run `pip install -r requirements.txt`.

### Read more:
* [Python 3.10](https://www.python.org/downloads/)
* [venv](https://docs.python.org/3/library/venv.html)
* [ANTLR4 runtime](https://www.antlr.org/download.html)
* [SNOMED CT US *Archive*](https://www.nlm.nih.gov/healthit/snomedct/archive.html)

## Backend setup
Jackalope is abstracted from backend database through `SQLAlchemy` library, 
allowing for easy integration with any SQL-compatible database. Currently, PostgreSQL 
and sqlite3 have been tested as backends, but no SQL code generated is platform-specific.

To connect to a database, you need to create a configuration file `connection_properties.json` in 
JSON format. Use `connection_properties.json.example` as a template.


| Field name     | Description                                                                                                                                         | Optional |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| "protocol"     | Database protocol as specified by SQLAlchemy. Currently, only "postgresql" and "sqlite" are tested, but all are supported.                          | No       |
| "ssh_address"  | Address of the SSH tunnel to use for connecting to the database. Leave empty if not using SSH tunnel.                                               | Yes      |
| "ssh_port"     | Port of the SSH tunnel to use for connecting to the database. Leave empty if not using SSH tunnel.                                                  | Yes      |
| "ssh_username" | Username for the SSH tunnel to use for connecting to the database. Leave empty if not using SSH tunnel.                                             | Yes      |
| "ssh_password" | Password for the SSH tunnel to use for connecting to the database. If not specified, but other ssh fields are present, will be prompted in `stdin`. | Yes      |
| "db_address"   | Address of the database to connect to. Localhost is accepted.                                                                                       | No       |
| "db_port"      | Port of the database to connect to. 5432 is default for Postgres.                                                                                   | No       |
| "db_user"      | Username for the database to connect to.                                                                                                            | No       |
| "db_password"  | Password for the database to connect to. If not specified, attempt to connect will be made without password.                                        | Yes      |
| "db_name"      | Name of the database to connect to.                                                                                                                 | No       |


**WARNING**: Jackalope will make changes to the database.

Jackalope has also a fallback option to work directly with Athena downloaded CSV files. In this case,
changes will be represented as _DELTA.csv files, which can be used to update the database manually.

### Read more:
* [SQLAlchemy supported engines](https://docs.sqlalchemy.org/en/14/core/engines.html)
* [Athena CSV files](https://athena.ohdsi.org/)

## Jackalope setup

Jackalope is a server architecture application, which can be run in a terminal or as a background process. 
It has a sepparate configuration file `config.json` in JSON format. It should be good enough in default state
for the most usecases.

Its fields are:
 * `host` - port to run the server on. Default is localhost.
 * `port` - port to run the server on. Default is 52252.
 * `snomed_path` - relative or absolute path to the SNOMED CT US RF2 files. Default is `snomed`.
 * `vocabs_path` - relative or absolute path to the vocabulary files. Default is `omop_vocab`. Will only be used in `csv` backend.
 * `backend` - backend to use. Can be `csv` or `sql`. Default is `sql`.
 * `pickle_ont` - path where to store (and look for) the binary file of cached SNOMED Ontology.
 * `connection_properties` - path to the connection properties file. Default is `connection_properties.json`.
 * `rebuild_omop` - whether to reset **all** custom concepts in the OMOP CDM instance on connect. Default is `false`.

 on the first run, Jackalope will pickle SNOMED CT ontology file for faster loading.