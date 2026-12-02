# Stage 4: Web Application, Data Management & Advanced Integration

## Application Aim and Functionality
The web application (`stage-4/app.py`) interfaces directly with the OWL 2 ontology (`stage-2/studentjobs.ttl`) and RDF knowledge graph (`stage-2/knowledge-graph.ttl`) via **Python RDFlib** and **SPARQL**, eliminating hardcoded domain lists. All role types, skills, schedules, employers, and Scottish locations are dynamically queried from the ontology at runtime.

## Core Features and SPARQL-Driven CRUD
- **Dynamic Ontology Integration:** Dropdowns and filters are populated via SPARQL `SELECT` queries against `sj:Job` subclasses and domain individuals.
- **Read:** SPARQL `SELECT` queries retrieve vacancies, skills, employers, and locations, applying DL axioms for `StudentFriendlyJob` and `MultiSkillJob`.
- **Create:** `POST /add` executes a SPARQL `INSERT DATA` update directly into `knowledge-graph.ttl` and persists it.
- **Update:** `POST /edit/<job_id>` executes SPARQL `DELETE WHERE` followed by `INSERT DATA` to modify RDF triples in place.
- **Delete:** `POST /delete/<job_id>` executes SPARQL `DELETE WHERE` to remove the vacancy individual.

## SPARQL Federation
Job types are federated with **Wikidata** using the SPARQL `SERVICE` keyword (`/api/federated/<job_type>` and `stage-3/queries/cq11-federated-wikidata.rq`), enriching local roles with external descriptions.

## How to Run
```bash
python -m pip install -r requirements.txt
python stage-4/app.py
```
Open a browser and navigate to: **`http://127.0.0.1:5000`**
