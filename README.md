# Participium — Piattaforma di Partecipazione Civica

> Progetto del corso di **Ingegneria del Software** — Politecnico di Torino, A.A. 2025/2026 (Gruppo 35).
> Web application per la segnalazione e la gestione di problematiche urbane: ingegneria dei requisiti, progettazione UML, campagna di verifica con **764 test automatizzati** e containerizzazione.

![Tests](https://img.shields.io/badge/test%20automatizzati-764-success)
![pytest](https://img.shields.io/badge/pytest-673%20test-0A9EDC?logo=pytest&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-91%20test%20UI-43B02A?logo=selenium&logoColor=white)
![Postman](https://img.shields.io/badge/Postman%2FNewman-acceptance-FF6C37?logo=postman&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-3%20servizi-2496ED?logo=docker&logoColor=white)
![UML](https://img.shields.io/badge/UML-6%20deliverable-8A2BE2)

---

## Il progetto

**Participium** è un sistema di partecipazione civica ispirato a piattaforme reali come [IRIS](https://iris.sad.ve.it/) (Comune di Venezia). Permette a un cittadino registrato di inviare una **segnalazione geolocalizzata** su una mappa OpenStreetMap della città (buche stradali, lampioni guasti, rifiuti abbandonati, barriere architettoniche…), corredata di titolo, descrizione, categoria e fino a 3 foto, e di seguirne l'avanzamento nel tempo.

Il dominio ruota attorno a quattro attori e a un ciclo di vita a stati finiti della segnalazione:

| Ruolo | Cosa può fare |
|---|---|
| **Visitatore** | Consulta mappa e tabella pubblica delle segnalazioni, filtra e cerca |
| **Cittadino** | Crea segnalazioni (anche anonime verso il pubblico), le segue, dialoga con gli operatori, riceve notifiche in-app ed email |
| **Operatore** | Verifica le segnalazioni in attesa, le prende in carico e ne aggiorna lo stato |
| **Amministratore** | Gestisce utenti e categorie, accede alle statistiche estese |

**Stati della segnalazione:** `Pending Approval` → `Assigned` → `In Progress` → `Suspended` / `Rejected` / `Resolved`, con transizioni validate lato server da una macchina a stati esplicita ([`core/status_flow.py`](src/backend/participium/core/status_flow.py)).

Descrizione completa del dominio: [`doc/Participium.md`](doc/Participium.md) (EN) · [`doc/Participium_it.md`](doc/Participium_it.md) (IT).

---

## Architettura in breve

Tre servizi containerizzati: SPA **React 19 / TypeScript** (Vite, Leaflet) → API REST **Flask 3.1** (`:5050/api/v1`, documentate in Swagger UI su `/apidocs/`) → **MySQL 8** via SQLAlchemy.

Due scelte architetturali rilevanti per la campagna di verifica: il backend è organizzato a strati — `routes → controllers → services → repositories → models` — con dependency injection esplicita ([`container.py`](src/backend/participium/container.py)) e gateway email/storage sostituibili, il che permette di testare ogni livello in isolamento; il frontend espone un contratto di `id` HTML stabili ([`domIds.ts`](src/frontend/src/domIds.ts)) su cui poggiano i test Selenium.

**Testing:** pytest, pytest-mock, pytest-cov, Selenium WebDriver, Postman/Newman. **Infra:** Docker, Docker Compose, GitLab CI.

---

## Verifica e test automation

Il cuore ingegneristico del progetto: **764 test automatizzati**, organizzati per tecnica di verifica, ciascuna applicata con il proprio criterio formale.

| Suite | Test | Tecnica |
|---|---:|---|
| [`tests/blackbox`](src/backend/tests/blackbox) | 180 | Classi di equivalenza e analisi dei valori limite sulle funzioni critiche, con stub dei servizi |
| [`tests/whitebox`](src/backend/tests/whitebox) | 46 | Copertura strutturale su grafo di flusso di controllo (nodi, archi, condizioni atomiche) |
| [`tests/unit`](src/backend/tests/unit) | 195 | Isolamento di controller, core e repository tramite mocking delle dipendenze |
| [`tests/integration`](src/backend/tests/integration) | 132 | Interazione reale fra strati su database SQLite in-memory |
| [`tests/e2e`](src/backend/tests/e2e) | 120 | Scenari end-to-end deterministici sull'intero stack applicativo |
| [`tests/selenium`](src/frontend/tests/selenium) | 91 | UI testing su browser, a copertura degli use case ufficiali |
| [`postman/`](src/backend/postman) | collection | Acceptance test HTTP: RBAC, validazione dei payload JSON, consistenza degli stati |

Aspetti metodologici rilevanti:

- **Determinismo** — le suite di integrazione ed e2e girano su SQLite in-memory ricreato per ogni test, senza dipendenze da stato esterno.
- **Attese esplicite** — i test Selenium usano `WebDriverWait` e selettori stabili, non `sleep` arbitrari.
- **Coverage segmentata** — black-box, white-box e restanti suite producono report di copertura separati, per misurare quanto ciascuna *tecnica* esercita il codice (dettagli in [`src/backend/README.md`](src/backend/README.md)).
- **Perimetro di coverage** — sono escluse le parti dichiarative (modelli ORM, enum, DTO, setup Swagger, config): il target è il comportamento eseguibile.
- **Difetti inchiodati, non aggirati** — quando un test rivela un bug dell'implementazione, la scelta adottata non è disattivare il test né correggere il codice sotto esame, ma **marcarlo `xfail(strict=True)` con la motivazione esplicita**. È una decisione deliberata: `strict=True` significa che nel momento in cui il difetto viene corretto il marker *fallisce*, obbligando ad aggiornare la documentazione — l'opposto di uno `skip`, che nasconderebbe il problema restando silenzioso per sempre. I difetti tracciati in questo modo sono tre:
  - il login fallisce se l'email viene digitata con maiuscole, perché l'identificativo non è normalizzato prima della query ([`test_authenticate.py`](src/backend/tests/blackbox/test_authenticate.py));
  - username, nome e cognome impostati a stringa vuota vengono ignorati invece di essere salvati ([`test_update_profile.py`](src/backend/tests/blackbox/test_update_profile.py));
  - l'estensione UC-08 non è implementata: su una ricerca senza risultati manca l'avviso e il link di esportazione resta attivo ([`test_home_page.py`](src/frontend/tests/selenium/test_home_page.py)).

### Eseguire i test

```bash
# Backend — suite completa con coverage
cd src/backend
python -m pytest --cov=participium --cov-report=term-missing

# Backend — singola tecnica di verifica
python -m pytest tests/blackbox
python -m pytest tests/whitebox

# UI — Selenium (richiede frontend e backend attivi)
cd src/frontend/tests/selenium
pip install -r requirements.txt
python -m pytest

# API — acceptance test via Newman (backend attivo su :5050)
newman run src/backend/postman/Participium.postman_collection.json \
  -e src/backend/postman/Participium.postman_environment.json
```

### Continuous Integration

La pipeline [`.gitlab-ci.yml`](.gitlab-ci.yml) esegue a ogni push tre job nello stage `test` — coverage del backend, acceptance test Postman/Newman e suite Selenium headless — pubblicando i report come artifact.

---

## Documentazione di progetto

L'intera fase di analisi e progettazione è versionata in repository come deliverable Markdown, con i diagrammi UML esportati in SVG/PDF.

| Deliverable | Contenuto |
|---|---|
| [01 — Project Management](doc/deliverable/01_ProjectManagement.md) | PBS, WBS, diagramma di Gantt, analisi del rischio (matrice P×I e strategie di mitigazione) |
| [02 — Requirements Engineering](doc/deliverable/02_RequirementsEngineering.md) | Stakeholder, context diagram, personas, requisiti funzionali (FR) e non funzionali (NFR), user story |
| [03 — Use Cases](doc/deliverable/03_UseCases.md) | Use case con narrative strutturate e matrice di tracciabilità verso i requisiti |
| [04 — Glossary & Deployment](doc/deliverable/04_GlossaryAndDeployment.md) | Modello concettuale del dominio (class diagram) e topologia fisica (deployment diagram) |
| [05 — Black-Box Report](doc/deliverable/05_BlackBoxReport.md) | Progettazione dei casi di test per classi di equivalenza e valori limite |
| [06 — White-Box Report](doc/deliverable/06_WhiteBoxReport.md) | CFG, criteri di copertura e tabelle di tracciabilità test/archi |

**Diagrammi:** [Gantt](data/official-documentation/01-project-management/01a-GanttDiagram.svg) · [Context](data/official-documentation/02-requirements-engineering/02a-ContextDiagram.svg) · [Use Case](data/official-documentation/03-use-cases/03a-UseCaseDiagram.svg) · [Class](data/official-documentation/04-glossary-and-deployment/04a-ClassDiagram.svg) · [Deployment](data/official-documentation/04-glossary-and-deployment/04b-DeploymentDiagram.svg)

---

## Avvio rapido

### Con Docker (consigliato)

**Prerequisiti:** Docker e Docker Compose; porte host `3306`, `5050` e `5173` libere.

```bash
git clone <url-repository>
cd Participium
docker compose -f docker/docker-compose.yml up --build
```

Il compose avvia MySQL, backend e frontend, attende che il database sia **effettivamente pronto** (healthcheck applicativo, non solo container avviato) e popola automaticamente categorie di riferimento e dati demo.

| Servizio | URL |
|---|---|
| Frontend | http://localhost:5173 |
| API backend | http://localhost:5050/api/v1 |
| Swagger UI | http://localhost:5050/apidocs/ |

**Credenziali demo:**

| Ruolo | Email | Password |
|---|---|---|
| Cittadino | `citizen@example.com` | `Citizen123!` |
| Operatore | `operator@example.com` | `Operator123!` |
| Amministratore | `admin@example.com` | `Admin123!` |

### Senza Docker

Il backend gira su SQLite locale e il frontend sul dev server di Vite. Istruzioni dettagliate (venv, variabili d'ambiente, modalità di seed) in [`src/backend/README.md`](src/backend/README.md) e [`src/frontend/README.md`](src/frontend/README.md).

---

## Struttura della repository

```
├── src/
│   ├── backend/           # Flask API — architettura a strati + suite pytest
│   └── frontend/          # SPA React/TypeScript + test Selenium
├── docker/                # Dockerfile backend/frontend e docker-compose.yml
├── postman/               # Collection in formato workspace Postman
│                          #   (versione eseguibile: src/backend/postman/)
├── doc/deliverable/       # I 6 deliverable ufficiali del corso
├── data/                  # Diagrammi UML esportati e materiale di supporto
├── task/                  # Consegne ufficiali delle task del corso
└── .gitlab-ci.yml         # Pipeline CI
```

---

## Il mio contributo

Progetto di gruppo. Le aree in cui ho contribuito:

- **Requirements engineering** — stakeholder e context diagram, definizione di user story, FR/NFR, stesura e revisione degli use case con la relativa tracciabilità verso i requisiti.
- **Project management** — PBS, WBS e diagramma di Gantt con analisi del percorso critico.
- **Modellazione UML** — contributi a class diagram e deployment diagram nel deliverable *Glossary & Deployment*.
- **Black-box e white-box testing** — progettazione dei casi di test per `AuthService.authenticate`, `parse_date`, `MessagingService._resolve_recipient` e altre funzioni critiche, con la relativa documentazione formale (classi di equivalenza, valori limite, CFG e tabelle di copertura).
- **Test automation** — implementazione e stabilizzazione della suite **Selenium** (login, register, home, new report, report detail, admin, operator) e degli **acceptance test Postman** su auth e system endpoint.
- **Coverage** — completamento della copertura di `participium/app.py` e riorganizzazione della struttura delle suite unit/blackbox/whitebox.
- **Containerizzazione** — Dockerfile del backend e integrazione nel setup Docker Compose multi-container.

---

## Team

Progetto del **Gruppo 35** del corso di Ingegneria del Software (Politecnico di Torino, A.A. 2025/2026):
Niccolò Cristoforetti · Luca Celentano · Marco Mammoliti · Carmine Giugno · Edoardo Demichelis.

> Repository a scopo accademico e dimostrativo. Le credenziali e i dati presenti sono di test, destinati esclusivamente all'ambiente di sviluppo locale.
