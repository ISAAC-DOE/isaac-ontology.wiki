# Measurement Block Definition

## 1. Definition

The **Measurement Block** is a semantic container representing a quantitative observation of a physical system. It encapsulates the *interpreted* outcome of an experimental procedure, decoupling the scientific result from the specific detectors, hardware protocols, or file formats used to acquire it. It serves as the primary interface for reporting experimental evidence within an ISAAC Record.

## 2. Role and Scope

The role of the Measurement block is to provide a machine-readable, physically meaningful report of the scientific outcome. It acts as a normalization layer, transforming instrument-specific raw data into domain-specific scientific quantities.

It is distinct from the **Acquisition Source**, which describes *where* the data came from, and the **Entity** (Sample/Device), which describes *what* was measured. The Measurement block describes *what* quantitative values were extracted as the final outcome. Procedural execution details, instrument control parameters, and acquisition mechanics belong outside the Measurement block.

## 3. The Raw Data Boundary

A strict architectural boundary exists between the Measurement block and raw acquisition data:

*   **Raw Data** (e.g., TIFF images, HDF5 archives, voltage logs) resides in external, immutable storage. It is never embedded in the record.
*   **Measurement Block** contains only **Interpreted Observables**: quantities that have been reduced, calibrated, or averaged to have physical meaning (e.g., "Temperature," "Absorbance," "Current Density").

The Measurement block references raw data via **Asset Pointers**, maintaining traceability without polluting the semantic graph with high-bandwidth streams.

## 4. Valid Payload

A valid Measurement payload consists exclusively of **Interpreted Observables**. These are typically:
*   **Reduced Vectors**: X/Y arrays representing a physical relationship (e.g., Energy vs. Intensity, Time vs. Concentration) after calibration and background subtraction.
*   **Scalar Metrics**: Single values extracted from the raw stream (e.g., Mean steady-state value, Peak position).
*   **Categorical States**: discrete classifications derived from the data (e.g., "Beam On," "Equilibrium_Reached").

Payloads represent the final interpreted result intended for comparison and reasoning, not diagnostic intermediates. Measurement payloads are optimized for scientific comparison, automated reasoning, and learning, rather than diagnostics, debugging, or instrument validation. Intermediate or partially reduced observables (e.g., single scans, un-averaged spectra, pre-alignment time traces) must not be included. Payloads must always specify **Units** for every numerical quantity.

## 5. Processing and Normalization

The Measurement block must declare the processing applied to transform raw data into the reported payload. This declaration is **descriptive**, not executable.
*   **Type**: A controlled vocabulary term describing the reduction level (e.g., "Background_Corrected," "Time_Averaged"). These terms must be drawn from a globally defined, shared vocabulary, not defined ad-hoc by the user.
*   **Method**: A citation or pointer to the algorithm, workflow, or notebook used.

The record does not contain the processing code itself; it contains a reference to the **Processing Recipe** (stored as an Asset).

## 6. Temporal and Experimental Alignment

Measurements are rarely instantaneous. The block must define the **Temporal Context** of the observation.
*   **Alignment**: How the reported values relate to the experimental timeline (e.g., "Average over last 10 seconds of hold").
*   **Conditions**: The state of the environment (e.g., Temperature, Pressure) *during* the specific measurement window.

This ensures that the interpreted payload is correctly contextualized within dynamic or transient experiments.

## 7. Quality Control (QC)

The Measurement block supports explicit **QC Signals**. These are structured flags indicating the validity of the observation.
*   **Status**: A binary or enumerated validity indicator (e.g., "Valid," "Compromised").
*   **Evidence**: The reason for the status assignment (e.g., "Saturation," "Beam Damage").

QC signals annotate a measurement but do not suppress, filter, or invalidate record ingestion. Flagged data may still be scientifically meaningful if properly labeled. QC signals must be strictly separated from the scientific payload.

## 8. Prohibitions

To maintain semantic stability and ingestibility, the Measurement block **must not contain**:
1.  **Binary Data**: No BLOBs, images, or encoded strings.
2.  **Raw Detector Streams**: No uncalibrated voltages, counts, or pixel arrays.
3.  **Executable Code**: No scripts or macros.
4.  **Hardware Layouts**: No description of motors, valves, or pinouts (this belongs in the System entity or Facility source metadata).
5.  **Ad-Hoc Keys**: No "Miscellaneous" or "User_Defined" bags of arbitrary properties.
