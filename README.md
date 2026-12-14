# TRAVELER

> **Deterministic product intelligence for messy industrial catalogs.**

**Live Demo:** [https://rishav-raj-genx.github.io/Traveller/](https://rishav-raj-genx.github.io/Traveller/)

TRAVELER is a browser-based data enrichment tool built for the **Hack2Skill Unilog "AI-Powered Product Intelligence for Industrial Commerce"** challenge. It turns a minimal six-column industrial catalog feed into a structured **252-column Unilog delivery record**, with every transformation visible and every uncertain result routed for human review.

No backend. No data upload. No invented certainty.

## The Problem

Industrial product catalogs are rarely clean enough for direct delivery. A single row may contain a manufacturer part number, a compressed description, placeholder brand values, distributor information, dimensions, and pack quantity, all in inconsistent formats.

Generic AI enrichment can make this worse. When a model has incomplete evidence, it may hallucinate a brand, product classification, specification, or taxonomy value that looks plausible but cannot be defended. In commerce data, a confident wrong value is often more damaging than a visible blank.

The challenge is therefore not just extracting more data. It is producing **traceable, schema-compliant data without obscuring uncertainty**.

## The Solution

TRAVELER treats each catalog row like a shop traveler moving through a series of controlled stations:

1. **Clean** - trims raw fields and converts known placeholder values such as `-- Unbranded --` to empty values.
2. **Identify** - separates manufacturer names from parenthesized manufacturer codes and selects a brand candidate from explicit fields or recognized description hints.
3. **Extract** - uses bounded regular expressions and pattern matching to isolate dimensions, pack quantities, and generic product types from descriptions.
4. **Generate** - creates practical invoice, mobile, short, and product-name fields from values already present in the source row.
5. **Validate** - assigns confidence, marks source-verified records, and routes low-confidence rows to the Traveler Cards review queue.

The pipeline is deterministic and rule-grounded. It does not claim knowledge that is not supported by the input or the small set of explicitly verified records included in the demo. Fields requiring external master data remain blank by design.

## Features

- **CSV intake** - browse for a file or drag and drop a catalog into the dashboard.
- **Real-time routing dashboard** - watch each batch move through Clean, Identify, Extract, Generate, and Validate stages.
- **Batch metrics** - see rows processed, brands identified, sizes extracted, rows needing review, and source-verified records.
- **Traveler Cards** - search and filter processed rows by all, passed, needs review, or source-verified status. Open a card for its detailed routing record and notes.
- **Confidence scoring** - explicit brands receive full confidence; recognized heuristic candidates receive a lower score; unsupported values remain unresolved.
- **Native extraction** - isolates common sizes such as `1/2 x 18`, pack quantities such as `6pc`, `50pk`, or `12 pack`, and generic product types such as sanding belts, discs, valves, and bearings.
- **Exact 252-column export** - download `Unilog_Delivery_Format_Output.csv` with one output row per input part and the delivery header defined by the application.
- **Privacy by architecture** - parsing and enrichment happen in the browser. Catalog contents are not sent to an application server.
- **Honest blanks** - taxonomy, LOV, brand master, UOM, imagery, warranty, and other unsupported fields are intentionally left blank instead of guessed.

## Architecture & Tech Stack

TRAVELER is deliberately small and deployable as a static page:

```text
CSV file / sample data
	|
	v
PapaParse header-aware CSV reader
	|
	v
Deterministic enrichment pipeline
  clean -> identify -> extract -> generate -> validate
	|
	+--> dashboard metrics and Traveler Cards
	|
	v
252-column Unilog CSV serializer and browser download
```

### Stack

- **HTML5** - page structure, upload controls, dashboard, cards, and modal detail view
- **CSS3** - responsive layout, blueprint-inspired visual system, status treatments, and reduced-motion support
- **Vanilla JavaScript (ES6+)** - application state, enrichment rules, rendering, filtering, validation, and export
- **PapaParse 5.4.1** - client-side CSV parsing with headers and empty-line handling
- **Static delivery** - no framework, build step, server, database, or API required for the demo

The delivery header is assembled in `index.html`: core Unilog fields, 50 attribute slots, and the remaining identifiers, measurements, media, documentation, and compliance fields total 252 columns.

## How to Run Locally

### Option 1: Open the page directly

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Click **Load 14-row Sample Instead** to try the included dataset, or upload a CSV using the six-column format below.
4. Click **Run Enrichment**, inspect the Traveler Cards, and download the output CSV.

### Option 2: Serve it locally

Any static HTTP server works. For example, from the project directory:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

### Input format

The input CSV should contain these six headers:

| Column | Purpose |
| --- | --- |
| `Mfg_Part_Num` | Manufacturer part number |
| `Part_Desc` | Raw product description |
| `E1_Brand` | First brand source |
| `Unilog_Brand` | Unilog brand source |
| `DIB_Brand` | DIB brand source |
| `Part_Manuf` | Manufacturer name, optionally followed by a code in parentheses |

PapaParse is loaded from the cdnjs CDN, so the first page load requires an internet connection. Once the library is available, catalog processing remains local to the browser.

## Current Scope

TRAVELER demonstrates the enrichment and delivery workflow, not a complete enterprise master-data system. Two rows in the sample are populated with manufacturer-source verification to show the difference between a verified record and a heuristic-only record.

The current demo does not populate fields that require authoritative external references, including:

- Department, Class, Fine, and Classpath taxonomy values
- Most controlled attribute values and LOV mappings
- Canonical manufacturer and brand master mappings
- Standardized UOM and fraction formatting
- UPC, EAN, GTIN, pricing, images, documents, warranty, and full compliance data

These omissions are surfaced in the UI so downstream users can distinguish "not found" from "not yet supported."

## Future Roadmap

- Add a backend API for taxonomy, LOV, UOM, brand, and manufacturer master lists.
- Add authenticated source connectors for manufacturer pages and catalog documents.
- Scale batch processing for larger catalogs with background jobs and progress persistence.
- Add schema validation, import diagnostics, and downloadable review corrections.
- Preserve deterministic rules as the default while making any future AI assistance evidence-bound, explainable, and human-auditable.

## Hackathon Context

Built for the **Hack2Skill Unilog AI-Powered Product Intelligence for Industrial Commerce** challenge. TRAVELER focuses on a practical principle for industrial data: **precision and traceability matter more than impressive-looking guesses**.
