# EHDS Patient Summary Alignment

Live site: [Patient Summary Viewer](https://ehds-patient-summary-alignment.ddeveloper72.dev/)

EHDS Patient Summary Alignment is a small Flask application for reviewing FHIR Patient Summary bundles as human-readable HTML. It was built to support comparison between an original IPS bundle, an EHDS/EU validator-facing bundle, and an Irish fully enhanced EHDS-aligned bundle.

The application helps reviewers answer two practical questions:

- What does the complete patient summary look like in a browser?
- What changed between IPS, EHDS, and the Irish enhanced patient summary?

Created with AI assistance. Review patient summary content, generated differentials, and exported reports before sharing externally.

## Sample Patients

The repository includes two synthetic patient summary examples used during development and review:

- Patrick Murphy - the Irish patient summary example used to show the smaller source IPS bundle and its EHDS alignment.
- Diana Ferreira - a richer patient summary example used to demonstrate fuller section coverage and differential reporting.

## Goals

This project was created to make patient-summary alignment review easier and more transparent.

- Render full FHIR Patient Summary content in a clean HTML view.
- Preserve the FHIR Composition section narrative where available, including XHTML tables.
- Surface Patient resource demographics and contact information, including address, telecoms, emergency contacts, next-of-kin, guardianship relationships, GP references, and managing organisation where encoded.
- Surface automatically generated organisational and administrative metadata, including custodian/issuer, author/legal authenticator, document status, document dates, and bundle identifiers.
- Let reviewers switch between IPS, EHDS, and Irish enhanced summary variants.
- Provide differential views for:
  - IPS vs EHDS
  - IPS vs Irish Fully Enhanced
  - EHDS vs Irish Fully Enhanced
- Export a standalone interactive HTML report that can be shared without running Flask.
- Keep styling in static assets, using Tailwind CSS for the live app and embedded CSS for exports.
- Document the application flow clearly enough for another developer to review or extend it.

## Screenshots

### Irish Patient Example: Patrick Murphy

![Patrick Murphy patient summary view](docs/screenshots/patrick-murphy-summary.png)

### Full Patient Summary: Diana Ferreira

![Full patient summary view](docs/screenshots/patient-summary-full.png)

### Differential View: Diana Ferreira

![Patient summary differential view](docs/screenshots/patient-summary-differential.png)

## How It Works

The project treats the source files as three variants of the same patient summary.

| Variant | Source |
| --- | --- |
| IPS | Patient source bundle in `EHDS_aligned_FHIR_resouces/patients/<patient>/source/bundle.json`, using the IPS Gazelle copy when present |
| EHDS | Gazelle/EU validator-facing bundle in `EHDS_aligned_FHIR_resouces/patients/<patient>/fhir/eu-eps-gazelle/bundle.json`, falling back to IPS Gazelle and then the aligned bundle if needed |
| Irish Fully Enhanced | EHDS-aligned Irish enhanced bundle in `EHDS_aligned_FHIR_resouces/patients/<patient>/fhir/ehds-aligned/bundle.json` |

The Flask route builds a dashboard model from those files, then renders either the live browser view or a standalone export. The comparison logic hashes sections and resources to identify added, removed, and changed items.

Each summary view also includes a **Document and administration** panel. This is populated from FHIR administrative resources and Composition metadata, for example:

- `Composition.custodian` resolved to the issuing/custodian `Organization`.
- `Composition.author` resolved to the author, GP, or legal authenticator resource present in the bundle.
- document type, status, date, Bundle timestamp, and Bundle identifier.

The application displays only values present in the FHIR Bundle; it does not invent missing GP or issuer details.

The **Patient details and contacts** panel is populated from the FHIR `Patient` resource. It displays demographics, address, telecoms, communication preferences, GP references, managing organisation, and `Patient.contact` relationships such as emergency contacts, next-of-kin, or guardianship where those values are present.

```mermaid
flowchart LR
    A[Patient source bundle] --> D[patient_summary.py]
    B[EU-EPS Gazelle bundle] --> D
    C[EHDS-aligned Irish bundle] --> D
    D --> E[Dashboard Model]
    E --> F[Flask HTML View]
    E --> G[JSON API]
    E --> H[Standalone HTML Export]
```

## Review Workflow

```mermaid
flowchart TD
    A[Select Patient] --> B[Choose Full Summary or Differential View]
    B --> C{Full Summary?}
    C -->|Yes| D[Inspect IPS, EHDS, or Irish Enhanced Narrative]
    C -->|No| E[Choose Comparison Pair]
    E --> F[Review Section Differences]
    F --> G[Review Resource Differences]
    D --> H[Export HTML if needed]
    G --> H
    H --> I[Share Standalone Review Document]
```

## Application Structure

```mermaid
mindmap
  root((EHDS Patient Summary Alignment))
    Flask App
      app.py
      Live HTML route
      JSON API
      Standalone export route
    Summary Model
      patient_summary.py
      Bundle loading
      Composition sections
      Patient metadata
      Patient contacts
      Administration metadata
      Differential hashes
    UI
      templates/index.html
      static/styles.css
      static/summary.js
      static/export-utilities.css
    Data
      EHDS_aligned_FHIR_resouces/patients
      source
      fhir variants
```

## Key Files

- `app.py` - Flask routes for the browser view, JSON API, and interactive HTML export.
- `patient_summary.py` - FHIR bundle loading, model building, patient selection, and differential logic.
- `templates/index.html` - Tailwind-backed template for full summary and differential views.
- `static/styles.css` - Application styling.
- `static/summary.js` - Browser-side view switching used by both live and exported HTML.
- `static/export-utilities.css` - Minimal Tailwind utility subset embedded into standalone exports.
- `EHDS_aligned_FHIR_resouces/patients/` - Self-contained patient folders with source, EHDS-aligned, IPS Gazelle, and EU-EPS Gazelle bundles.
- `Test_documents/` - Legacy original IPS source bundles retained for compatibility.

## Running Locally

Create or activate the virtual environment, install dependencies, and run Flask:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Then open:

```text
http://127.0.0.1:5050/
```

## Deploying to Heroku

This repository is configured for Heroku with a `Procfile` that starts the
application using Gunicorn. Heroku installs the pinned packages from
`requirements.txt` during the build.
The `runtime.txt` file pins Heroku to Python 3.12.4, which has compatible
Linux wheels for the native packages in the requirements file.

To enable automatic deployment from GitHub:

1. Create a Heroku app and open its **Deploy** tab.
2. Select **GitHub** under Deployment method and connect the repository
  `ddeveloper72/ehds-patient-summary-alignment`.
3. Select the branch to deploy, then enable **Automatic deploys**.
4. Use **Manual deploy** once to confirm the first build succeeds.

Heroku serves the app on its assigned port through the `web` process defined
in `Procfile`. Do not commit real patient-identifiable data or secrets.

## Exporting a Standalone Report

Use the `Export HTML` button in the browser. The generated file embeds the CSS and JavaScript needed for interactive switching, so recipients can open it directly in a browser without this Flask app.

The export route is also available directly:

```text
http://127.0.0.1:5000/export/interactive?patient=diana-ferreira
```

## JSON API

The same dashboard model used by the template can be inspected as JSON:

```text
http://127.0.0.1:5000/api/summary?patient=diana-ferreira
```

## Differential Approach

The differential view compares two kinds of data:

- Composition sections: title, code, empty reason, section entries, and normalized narrative text.
- Bundle resources: keyed by `ResourceType/id`, with `meta` omitted from the hash to avoid treating packaging/profile metadata as clinical content changes.

Each comparison reports:

- Items only in the left variant.
- Items only in the right variant.
- Items present in both but changed.

This is intended as a reviewer aid, not a clinical conformance validator.

## Data and Sharing Notes

- Do not use real patient-identifiable data in public repositories or public validation services.
- Confirm example bundles are synthetic or fully anonymised before publishing screenshots or exports.
- Review standalone exports before sharing externally.
- This project supports alignment review, but formal EHDS/IPS conformance still requires validation against the selected profiles and terminology bindings.
