# Research Companion

**Version 0.2.1 | AI-assisted research methodology learning for IT students**

Turn a research interest into questions you can investigate, compare and refine.

Designed to help IT master’s students understand research concepts and develop a clear research pathway.

[Open Research Companion](https://research-companion-sane.onrender.com/) · [Source repository](https://github.com/Sylvia-Green/Research-Companion)

Developed by **Sane Yu** as part of the Teaching Journal / Writing Journal initiative.

## 1. About the project

Research Companion is an educational web application that guides students through the early stages of academic research. It connects research interests, computing disciplines, research questions, literature discovery and preliminary evidence comparison in one structured workflow.

The goal is not to automate the writing of a research paper. It is to help students understand what to do next, why each step matters, and how to justify their own research decisions.

> Remove unnecessary confusion, not necessary intellectual effort. AI can suggest; the researcher must decide, verify and justify.

## 2. Research learning workflow

| Stage | Application feature | Learning objective |
| --- | --- | --- |
| 01 | Define your research interest | Distinguish an application domain, a specific topic, an IT discipline and a research purpose. |
| 02 | Explore candidate questions | Compare three AI-generated research questions and optionally add one question of your own. |
| 03 | Research Question Quality Gate | Evaluate alignment, clarity, researchability, feasibility and ethical considerations. |
| 04 | Select one question and discover literature | Learn to extract research concepts, find alternative search terms, review search expressions and retrieve relevant publications. |
| 05 | Literature comparison matrix | Compare the stated questions or aims, methods, findings and reported limitations of existing studies. |

### 2.1 Define your research interest

The selection logic separates three layers without adding extra layer headings to the interface.

- **Research domain:** choose a broad application domain, then a related narrow domain, and optionally enter a specific topic or short keyword phrase.
- **Research field:** choose an IT or computing specialization, such as machine learning, software engineering, IoT, cybersecurity or digital signal processing.
- **Research type:** identify the primary purpose of the investigation.

Example:

| Input | Example selection |
| --- | --- |
| Broad domain | Health Care |
| Narrow domain | Neurotechnology & Neuroscience |
| Specific domain | Alzheimer's Disease |
| Research field | Digital Signal Processing |
| Research type | Comparative |

The application offers 13 broad domains, dependent narrow-domain options, 20 computing specializations and 11 research types. The first actual broad domain, research field and research type are selected by default. The student must choose a narrow domain before completing the remaining inputs.

The research type options are Descriptive, Comparative, Explanatory, Causal, Predictive, Design Science, Optimization, Theoretical, Qualitative, Evidence Synthesis, and Measurement / Reliability / Agreement. These are teaching-oriented categories that may overlap; they are not a mutually exclusive taxonomy of research designs.

### 2.2 Generate and evaluate research questions

Gemini generates three distinct preliminary research questions, each with a rationale, possible methodology, data or evidence requirements, and points to verify. Students may add one original question after the generated candidates (up to 600 characters).

The Quality Gate evaluates all three or four questions using the same eight criteria:

1. Broad and narrow domain alignment.
2. Specific topic alignment, when supplied.
3. Substantive contribution of the selected IT field.
4. Research type alignment.
5. Clarity and scope.
6. Methodological researchability.
7. Data feasibility.
8. Ethics and practicality.

A question can pass for further exploration, require revision, or be classified as not aligned. A suggested revision is not a verified final question. Students should review and justify any changes. Data availability, ethics approval and novelty remain unverified.

### 2.3 Build a literature search strategy

Select exactly one reviewed research question. A suitable suggested revision may also be adopted explicitly for exploratory searching.

The AI prepares a guided search strategy containing:

- Extracted research concepts, such as a population, technology, comparison or outcome.
- Alternative keywords and synonyms.
- Two complementary, editable search expressions.
- Explanations of why each concept and search expression is useful.

For example, a question about personalized employee training could lead to:

```text
"personalized training" AND "employee development"
("adaptive learning" OR "tailored training") AND "workplace training"
```

Students review and confirm the expressions before searching. They can edit them or regenerate the strategy. The selected research question remains fixed for the search.

### 2.4 Discover related publications

OpenAlex retrieves actual publication records. Gemini does not create the citation metadata or publication links.

The application displays up to 10 deduplicated results, including the title, author information, publication year, venue, publication type, available abstract and DOI or OpenAlex link. Records marked as retracted or paratext are excluded. Search relevance and publication metadata still require researcher review.

### 2.5 Construct a comparative literature matrix

Gemini examines the available abstracts and proposes a preliminary relevance assessment for each retrieved paper. The matrix includes:

| Paper and link | Relevance | Research question or stated aim | Method | Findings | Reported limitations |
| --- | --- | --- | --- | --- | --- |
| Retrieved publication | Direct, related, weak or uncertain | Available evidence | Available evidence | Available evidence | Available evidence |

The backend checks that extracted excerpts appear in the corresponding abstract. Missing or unverified information is labelled rather than fabricated. Papers without abstracts are explicitly identified. Analysis runs in batches of up to five publications; completed rows are preserved if a later batch fails.

The completed matrix can be downloaded as CSV for further review in Excel or Google Sheets.

## 3. System architecture

```mermaid
flowchart TD
    A[Browser: Research Companion] --> B[Flask backend on Render]
    B --> C[Gemini / OpenAI-compatible API]
    B --> D[OpenAlex Works API]
    C --> B
    D --> B
    B --> A
```

| Component | Technology |
| --- | --- |
| Frontend | HTML, CSS and JavaScript |
| Backend | Python and Flask |
| AI provider | Google Gemini through its OpenAI-compatible Chat Completions API |
| Literature retrieval | OpenAlex Works API |
| HTTP client | Python requests |
| Web server | Gunicorn |
| Version control | GitHub |
| Cloud deployment | Render |
| Database | None in the current version |
| Export | CSV |

The banner photo is embedded in `index.html`; no separate image file is needed. The browser communicates with the Flask backend using same-origin API requests. Provider credentials stay on the server.

## 4. Repository structure

```text
Research-Companion/
├── index.html         # Interface, embedded banner photo and browser logic
├── app.py             # Flask routes, AI prompts, validation and OpenAlex integration
├── requirements.txt   # Flask, requests and Gunicorn dependencies
└── README.md          # Project documentation
```

## 5. Run locally

### Preview mode

Open `index.html` directly in a browser to explore the interface and template-based teaching examples. The AF case study button provides an example based on wearable atrial fibrillation research. AI review and live literature discovery require the configured Flask backend.

### Local Flask server

Clone the repository and install the dependencies:

```bash
git clone https://github.com/Sylvia-Green/Research-Companion.git
cd Research-Companion
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open <http://127.0.0.1:8000/>. On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1` instead.

Without AI configuration, the app runs in preview mode. To enable live AI features, set the environment variables described below in the environment from which Flask is started.

## 6. Configure the AI provider

Use an API credential from [Google AI Studio](https://aistudio.google.com/api-keys). A chat subscription and API access are separate products; API quotas, billing and model availability depend on the associated API project.

| Environment variable | Required? | Purpose / example |
| --- | --- | --- |
| `AI_API_KEY` | Yes, for AI mode | Your private provider API key. |
| `AI_MODEL` | Yes, for AI mode | Available model ID(s), e.g. `gemini-3.8-flash,gemini-3.5-flash-lite` (the project's configured example). |
| `APP_ACCESS_KEY` | Yes, for AI mode | Your own strong, private app access passphrase. |
| `AI_API_BASE` | Set explicitly for Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` |
| `AI_REASONING_EFFORT` | Optional | Defaults to `low` for Gemini. `off` omits the parameter. |
| `OPENALEX_API_KEY` | Optional in code | Your OpenAlex credential, when needed for API access or usage limits. |

Multiple model IDs may be separated by commas. The backend attempts fallback models on suitable provider failures, within its request budget. Check which models your API project actually supports before configuring them; model names in this README describe the project's existing configuration rather than a guarantee of current availability.

Set the variables locally or through Render's Environment settings. Never enter the provider API key in the webpage; the browser asks only for the separate application access passphrase.

## 7. Deploy on Render

1. Upload the current `index.html`, `app.py`, `requirements.txt` and `README.md` to the GitHub repository root.
2. Create or update a Python **Web Service** in [Render](https://dashboard.render.com/) linked to the `main` branch.
3. Use the deployment settings below.
4. Add the environment variables from Section 6 and save/deploy.
5. Open the service URL and test the full research workflow.

| Setting | Value |
| --- | --- |
| Runtime | Python |
| Branch | `main` |
| Region | Oregon (US West), as used in the working deployment |
| Build command | `pip install -r requirements.txt` |
| Start command | `gunicorn --timeout 60 app:app` |
| Health check path | `/api/status` |

The Oregon deployment was selected after the earlier Singapore service encountered a Gemini location error. This is a project-specific troubleshooting outcome, not a guarantee of API availability in any particular region.

Use the same repository for future updates. GitHub Pages can host the static preview, but it cannot execute the Flask backend.

### Verify deployment

Visit <https://research-companion-sane.onrender.com/api/status> (or the equivalent route on your deployment).

With AI configured, the endpoint returns `mode: ai`, the provider and configured models. With no AI configuration, it returns `mode: preview`. An incomplete configuration produces `mode: configuration_error`.

The status endpoint confirms configuration presence, not actual provider connectivity. Generate a question, run the Quality Gate, review a search strategy, search OpenAlex and build a matrix to verify the live integration.

## 8. Backend API endpoints

| Method | Route | Responsibility |
| --- | --- | --- |
| GET | `/` | Serve the research interface. |
| GET | `/api/status` | Report operating mode and configured models. |
| POST | `/api/questions` | Generate candidate research questions. |
| POST | `/api/quality-gate` | Evaluate the three or four submitted questions. |
| POST | `/api/literature-plan` | Extract concepts, alternative terms, suggested expressions and explanations. |
| POST | `/api/literature-search` | Retrieve and deduplicate OpenAlex publication records. |
| POST | `/api/literature-matrix` | Extract and validate available abstract evidence in batches. |

All POST endpoints require the private app access code in the `X-App-Access` request header. Retrieved paper records are signed by the backend to bind them to the selected question and prevent substitution of arbitrary abstracts before matrix extraction.

## 9. Troubleshooting

| Symptom | Suggested action |
| --- | --- |
| Invalid app access code | Verify `APP_ACCESS_KEY`, not `AI_API_KEY`. |
| Preview mode or setup needed | Check the required environment variables and redeploy. |
| HTTP 400 / invalid API key | Verify the API credential, endpoint and request configuration. |
| User location is not supported | Check provider region eligibility and the server network; review the deployment region. |
| HTTP 429 | Check provider quota and rate limits. |
| HTTP 503 / high demand | Retry later or use an available configured fallback model. |
| Model returns invalid or incomplete JSON | Retry the action and check model support and reasoning/output settings. |
| OpenAlex access or quota error | Check OpenAlex API access and `OPENALEX_API_KEY`, if configured. |
| Few or no related papers | Review the expressions, remove overly restrictive terms or try synonyms. |
| Matrix stops midway | Use **Retry remaining papers**; previously completed rows are retained. |

Use Render's application logs and search for `AI_DIAGNOSTIC` when diagnosing provider failures. The diagnostic messages record error classifications rather than raw prompts or API credentials. Keep screenshots and logs free of secrets.

## 10. Research integrity, privacy and limitations

- AI-generated questions are preliminary suggestions, not established research gaps.
- A Quality Gate pass is a recommendation to explore literature, not scientific approval.
- Search results are a limited exploratory sample, not an exhaustive or systematic review.
- The literature matrix is based on available abstracts, not full-text critical appraisal. Exact excerpt matching guards against fabricated text but does not establish correct interpretation.
- Students must read the papers, verify references and evidence, and independently evaluate methodological validity, data access, ethics and feasibility.
- The application does not establish novelty, ethics approval, clinical validity or publication suitability.
- Research inputs and retrieved abstracts are sent to the configured AI service for processing. Do not enter personal, sensitive or confidential unpublished data without suitable authorization and privacy arrangements.
- The shared access passphrase is prototype protection, not a complete multi-user authentication system. Before student-wide deployment, implement individual access controls, request and spending limits, and appropriate privacy safeguards.
- Never commit API keys, passwords or local credential files to GitHub. Rotate any exposed credentials.
- Research state is not stored in a persistent database. Download the matrix and keep independent research notes before refreshing or closing the session.

## 11. Alignment with the Writing Journal

| Phase | Research activity | Implementation status |
| --- | --- | --- |
| 1 | Research interest and domain exploration | Implemented |
| 2 | Literature discovery | Implemented |
| 3 | Understanding existing research | Preliminary abstract-based support |
| 4 | Comparative literature matrix | Implemented for retrieved abstracts |
| 5 | Evidence-based research gap identification | Planned |
| 6 | Final research question formulation | Planned; current RQs are provisional |
| 7 | Reproduction and understanding of existing methods | Planned |
| 8 | Proposed methodology | Planned |
| 9 | Experimental design and validation | Planned |
| 10 | Critical evaluation and interpretation | Planned |
| 11 | Academic writing | Planned |
| 12 | Publication and peer review | Planned |

## 12. Version history

| Version | Main improvement |
| --- | --- |
| 0.1 | Initial Research Question Explorer and template preview |
| 0.1.1 | AI provider integration, diagnostic logging and model fallback |
| 0.1.2 | Broad and narrow domain selection |
| 0.1.3 | Three-layer research architecture with IT-only research fields |
| 0.1.4 | Optional user-defined question and Research Question Quality Gate |
| 0.2 | Single-question selection, OpenAlex discovery, comparative literature matrix and CSV export |
| **0.2.1** | Personalized banner with embedded photo, guided concept extraction, synonyms, explained search expressions and student confirmation |

### Next milestone

Critical literature analysis and evidence-based research gap identification, with the researcher retaining responsibility for verifying sources and justifying decisions.

---

**Research Companion is a learning aid for developing independent researchers, not a replacement for research supervision or academic judgment.**
