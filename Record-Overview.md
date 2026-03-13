# ISAAC AI-Ready Record Model

## 1. Definition

An **ISAAC Record** is a stable, versioned unit of interpreted scientific knowledge. It captures a discrete quantum of scientific evidence—whether experimental, computational, or theoretical—structured specifically for meaningful exchange between automated systems.

A record represents one coherent, interpreted unit of scientific evidence, distinct from a single raw scan or an entire experimental campaign.

Records are designed to be:
*   **Comparable**: A "Performance" record from a synchrotron facility is structurally identical to one from a benchtop lab or a simulation.
*   **Ingestible**: AI agents can reason over the record content without requiring ad hoc data cleaning or file parsing.
*   **Traceable**: Every record maintains precise provenance and chain of custody back to its origin.

**Note**: Raw data (e.g., detector logs, binary files) is **external** to the record. The record contains only the interpreted meaning and pointers to the raw assets.

## 2. Orthogonal Dimensions

Every record is classified by two orthogonal dimensions: **Record Domain** (What is it?) and **Acquisition Source** (Where did it come from?).

### Record Domain
Answers: *What kind of scientific knowledge is represented?*
*   **Characterization**: Observation of inherent material properties and structure.
*   **Performance**: Functional behavior under active or operative conditions.
*   **Theory**: Derived quantities, energetic relationships, or governing parameters defined by theoretical frameworks.
*   **Simulation**: Forward-modeled observables or computed outputs intended to reproduce or predict physical measurements.
*   **Derived**: Synthesis and aggregation of multiple primary records to create higher-level summaries.

### Acquisition Source
Answers: *Where did this knowledge originate?*
*   **Facility**: Large-scale shared user facilities.
*   **Laboratory**: Individual PI laboratories or benchtop instruments.
*   **Computation**: High-performance computing clusters or local workstations.
*   **Literature**: Extracted data from published scientific manuscripts.
*   **Database**: Federated material databases.
*   **Industrial**: Corporate R&D datasets.

**Design Rationale**: Decoupling *Source* from *Domain* ensures that a "Performance" record has a consistent schema regardless of whether it was measured yesterday or extracted from a 1980s paper. Literature is treated as a valid *Source* of data, not a separate schema.

## 3. Core Entities

Every record must describe *what* is being studied using at least one of the following entities:

*   **Sample**: A material substance (e.g., powder, fluid, thin film).
*   **Device**: A functional engineered object (e.g., electrode, battery cell, transistor).
*   **System**: A complex assembly of interacting components (e.g., flow station, beamline endstation).

**Constraint**: At least one entity block must be present. Ideally, they are composable (e.g., a Device implies a Sample). These entities exist independently of how the information was acquired.

## 4. Content Blocks

The scientific evidence is contained within three logically distinct but composable blocks. At least one must be present:

*   **Measurement**: Quantitative observations from physical instruments (used by Facility/Laboratory sources).
*   **Computation**: Parameters and outputs from numerical simulations (used by Computation source).
*   **Literature**: Bibliographic metadata and extraction context (used by Literature source).

Multiple blocks may coexist. For example, a record might contain a **Literature** block (citation) and a **Measurement** block (the data extracted from that paper).

## 5. Descriptors

Descriptors are the primary machine-readable payload. They encode scientific meaning, not raw observables.
*   **Absolute Descriptors**: Intrinsic properties (e.g., "Edge Position = 8980.4 eV").
*   **Differential Descriptors**: Changes relative to a reference state (e.g., "Shift vs. Reference = +0.5 eV").

Descriptors are the preferred surface for autonomous agentic reasoning, with full payloads serving as supporting context when detailed inspection is required. Descriptors must always include **provenance** (who/what generated them) and **uncertainty** (strict error bars).

## 6. Assets

Assets are external digital objects linked to the record. They ensure reproducibility without bloating the semantic graph.
*   **Raw Data Pointers**: URIs to immutable archives of instrument logs.
*   **Reduction Products**: URIs to full-resolution processed files (e.g., CSV, XDI) that are too large to embed.
*   **Processing Recipes**: URIs to the specific code/workflow versions used to generate the record.

## 7. Design Principles

1.  **Semantic Stability**: The schema definition is versioned and immutable once published.
2.  **Minimal Required Structure**: Optionality is maximized to prevent "schema fatigue," provided the core semantic contract is met.
3.  **Extensibility**: New domains or techniques can be added without breaking existing parsers.
4.  **Agentic Reasoning**: The structure prioritizes unambiguous key-value pairs and relationships over free-text descriptions, enabling autonomous agents to traverse the knowledge graph.

## Controlled Vocabulary

```yaml
source_type:
  description: "Origin of the data acquisition."
  values: [facility, laboratory, computation, literature, database, industrial]
record_domain:
  description: "Scientific domain of the record content."
  values: [characterization, performance, simulation, theory, derived]
record_type:
  description: "Fundamental nature of the record."
  values: [evidence, intent, synthesis]
```
