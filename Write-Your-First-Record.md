# Write Your First Record

> Truth order: `schema/isaac_record_v1.json` > `data/vocabulary.json` > this page.

**Before the first record:** read [What an ISAAC record is](Record-Granularity). One record holds one result, so a paper usually yields several records, and some things a paper states (a comparison, a conclusion, a survey of other work) are no record at all.

The fastest path to a valid record: copy the example below (it is CI-validated on every schema change), replace the values, validate, submit.

## The flow

Every call needs your key ([Query-API](Query-API)): `Authorization: Bearer <key>`.

1. **Read** `GET /portal/api/contract`: what one record is, the procedure for deciding what goes in it, what is never a record, and worked examples, as data. It is the same text as [What an ISAAC record is](Record-Granularity); every validation response points to it.
2. **Check** with `POST /portal/api/validate`: a dry run. Its `outcome` says what a submission would do: `publish`, `hold` or `reject`. Errors reject the record. **Hold warnings** (listed in `hold`) keep it private until fixed. Other warnings are accepted, and each names its fix.
3. **Submit** with `POST /portal/api/records`. **201**: published (the response echoes remaining warnings). **409 `held`**: stored privately and not published. It is not visible to anyone else, in search results, or to discovery agents. Fix the fields the response names. Send a version without hold warnings with `POST` or `PUT /portal/api/records/<id>`; it is then published. Stop a batch at the first held record. **400**: rejected. `GET /portal/api/records/held` lists your held records; at 20, further records that would be held are refused and not stored (records with no hold warnings still publish) until you fix or discard a held record.
Afterwards:

- `PUT /portal/api/records/<id>` corrects a record of yours; the earlier version is kept ([Query-API](Query-API#correcting-a-record)).
- `GET /portal/api/records/<id>/quality` rechecks any record's current warnings at any time.
- `GET /portal/api/records/attention`: your stored records that no longer meet the current rules, each error with its fix, and the warnings your stored records carry, counted apart (Validation-Rules, "Your stored records when the rules tighten").

Rejections TEACH: unknown-field errors list the allowed fields at that exact location. Trust them over any prose.

## Complete CO2RR performance record (validator-passing)

```json
{
 "isaac_record_version": "1.05",
 "record_id": "01JFH5Z0A3S9H2ZI5X9P6M4O0E",
 "record_type": "evidence",
 "record_domain": "performance",
 "source_type": "laboratory",
 "timestamps": {
  "acquired_start_utc": "2025-12-16T14:00:00Z",
  "acquired_end_utc": "2025-12-16T16:00:00Z",
  "created_utc": "2025-12-16T17:30:00Z"
 },
 "sample": {
  "material": {
   "name": "Cu nanoparticles on GDE",
   "formula": "Cu",
   "provenance": "synthesized",
   "identifiers": [
    {
     "scheme": "internal",
     "value": "CuNP-batch-2025-07"
    }
   ],
   "notes": "7 nm Cu nanoparticles spray-coated on gas diffusion electrode (PTFE-treated carbon paper)."
  },
  "sample_id": "GDE-CuNP-2025-042",
  "sample_form": "film",
  "electrode_type": "GDE",
  "composition": {
   "catalyst_loading_mg_cm2": 1.5
  },
  "geometry": {
   "geometric_area_cm2": 1.0
  }
 },
 "context": {
  "environment": "in_situ",
  "temperature_K": 298.15,
  "temperature_basis": "room_temperature",
  "reaction": {
   "name": "CO2RR",
   "drive": "electrochemical",
   "catalysis": "heterogeneous"
  },
  "electrochemistry": {
   "cell_type": "flow_cell",
   "control_mode": "potentiostatic",
   "potential_setpoint_V": -1.0,
   "potential_scale": "RHE",
   "ir_compensation": {
    "method": "automatic",
    "percent": 85
   },
   "electrolyte": {
    "name": "KHCO3",
    "concentration_M": 1.0
   },
   "pH": 6.8,
   "pH_basis": "nominal",
   "reference_electrode": {
    "type": "Ag/AgCl",
    "filling_solution": "3.0 M KCl",
    "offset_V_vs_SHE": 0.21,
    "offset_basis": "tabulated"
   },
   "potential_vs_RHE": {
    "value_V": -1.0,
    "rhe_basis": "reported_as_RHE",
    "ir_corrected": "yes",
    "conversion": {
     "input_path": "context.electrochemistry.potential_setpoint_V",
     "from_scale": "RHE",
     "formula": "identity (setpoint already on RHE scale; lab converted from Ag/AgCl at acquisition)",
     "converted_by": "example_template",
     "converted_utc": "2025-12-16T17:30:00Z"
    }
   }
  },
  "transport": {
   "liquid_flow": [
    {
     "compartment": "catholyte",
     "mode": "recirculating"
    }
   ],
   "streams": [
    {
     "stream_id": "co2",
     "phase": "gas",
     "to": "cathode_gas_side",
     "composition": "CO2",
     "flow_rate": {
      "value": 20.0,
      "unit": "sccm"
     }
    }
   ],
   "supply": [
    {
     "species": "CO2",
     "role": "reactant",
     "source": "external_stream",
     "stream_id": "co2",
     "path": "porous_electrode",
     "arrival_phase": "gas",
     "side": "cathode"
    }
   ]
  }
 },
 "system": {
  "domain": "experimental",
  "technique": "chronoamperometry",
  "facility": {
   "facility_name": "LBNL_MSD",
   "organization": "LBNL",
   "laboratory": "Flow_Cell_Lab"
  },
  "instrument": {
   "instrument_type": "potentiostat",
   "instrument_name": "Station-2_Biologic_VMP3",
   "vendor_or_project": "BioLogic"
  },
  "configuration": {
   "counter_electrode": "Pt_mesh",
   "gc_column_type": "PLOT_Q",
   "gc_model": "SRI_8610C",
   "product_detection_gas": "GC",
   "product_detection_liquid": "NMR"
  }
 },
 "measurement": {
  "processing": {
   "steps": [
    "gc_analysis",
    "fe_calculation",
    "steady_state_extraction"
   ],
   "recipe_link": {
    "rel": "processing_recipe",
    "target": "workflow://co2rr_fe_calculator/v3.0"
   }
  },
  "series": [
   {
    "series_id": "chronoamperometry_trace",
    "independent_variables": [
     {
      "name": "time",
      "unit": "s",
      "values": [
       0,
       600,
       1200,
       1800,
       2400,
       3000,
       3600
      ]
     }
    ],
    "channels": [
     {
      "name": "current_density",
      "unit": "mA/cm2",
      "role": "measured_response",
      "values": [
       -150.1,
       -150.3,
       -150.8,
       -150.5,
       -150.2,
       -150.5,
       -150.4
      ]
     },
     {
      "name": "potential_readback",
      "unit": "V_RHE",
      "role": "control_readback",
      "values": [
       -1.0,
       -1.0,
       -1.0,
       -1.0,
       -1.0,
       -1.0,
       -1.0
      ]
     }
    ]
   },
   {
    "series_id": "gas_chromatography_samples",
    "independent_variables": [
     {
      "name": "injection_time",
      "unit": "s",
      "values": [
       900,
       1800,
       2700,
       3600
      ]
     }
    ],
    "channels": [
     {
      "name": "co_concentration",
      "unit": "ppm",
      "role": "measured_response",
      "values": [
       450,
       455,
       448,
       452
      ]
     },
     {
      "name": "ethylene_concentration",
      "unit": "ppm",
      "role": "measured_response",
      "values": [
       1200,
       1250,
       1240,
       1260
      ]
     },
     {
      "name": "hydrogen_concentration",
      "unit": "ppm",
      "role": "measured_response",
      "values": [
       800,
       810,
       795,
       805
      ]
     }
    ]
   }
  ],
  "qc": {
   "status": "valid",
   "evidence": "Stable current within 5% over hold duration. GC injections show consistent product concentrations."
  }
 },
 "assets": [
  {
   "asset_id": "raw_echem_gc_log",
   "content_role": "raw_data_pointer",
   "uri": "facility-archive://LBNL/2025/projects/CO2RR/run_042/raw_data.zip",
   "media_type": "application/zip",
   "sha256": "not_available",
   "notes": "Contains potentiostat logs (.mpt) and GC chromatography reports (.xls)."
  },
  {
   "asset_id": "reduced_performance_summary",
   "content_role": "reduction_product",
   "uri": "facility-archive://LBNL/2025/projects/CO2RR/run_042/performance_summary.json",
   "media_type": "application/json",
   "sha256": "not_available",
   "notes": "Aggregated inputs and calculated FE values."
  },
  {
   "asset_id": "fe_calculation_script",
   "content_role": "processing_script",
   "uri": "workflow://co2rr_fe_calculator/v3.0",
   "media_type": "text/x-python",
   "sha256": "not_available",
   "notes": "Standard GC-to-FE conversion script."
  }
 ],
 "descriptors": {
  "outputs": [
   {
    "label": "steady_state_metrics",
    "generated_utc": "2025-12-16T18:00:00Z",
    "generated_by": {
     "agent": "flow_cell_analyzer",
     "version": "1.0"
    },
    "descriptors": [
     {
      "name": "steady_state_current_density",
      "kind": "absolute",
      "source": "auto",
      "value": -150.5,
      "unit": "mA/cm2",
      "definition": "Mean total current density during last 10 minutes of potentiostatic hold.",
      "uncertainty": {
       "sigma": 2.1,
       "unit": "mA/cm2"
      }
     },
     {
      "name": "faradaic_efficiency.H2",
      "kind": "absolute",
      "source": "auto",
      "value": 0.105,
      "unit": "fraction",
      "definition": "Faradaic efficiency for Hydrogen (H2) evolution.",
      "uncertainty": {
       "sigma": 0.008,
       "unit": "fraction"
      }
     },
     {
      "name": "faradaic_efficiency.CO",
      "kind": "absolute",
      "source": "auto",
      "value": 0.152,
      "unit": "fraction",
      "definition": "Faradaic efficiency for Carbon Monoxide (CO) production.",
      "uncertainty": {
       "sigma": 0.005,
       "unit": "fraction"
      }
     },
     {
      "name": "faradaic_efficiency.C2H4",
      "kind": "absolute",
      "source": "auto",
      "value": 0.428,
      "unit": "fraction",
      "definition": "Faradaic efficiency for Ethylene (C2H4) production.",
      "uncertainty": {
       "sigma": 0.012,
       "unit": "fraction"
      }
     },
     {
      "name": "faradaic_efficiency.C2H5OH",
      "kind": "absolute",
      "source": "auto",
      "value": 0.181,
      "unit": "fraction",
      "definition": "Faradaic efficiency for Ethanol (C2H5OH) production.",
      "uncertainty": {
       "sigma": 0.01,
       "unit": "fraction"
      }
     },
     {
      "name": "total_faradaic_efficiency",
      "kind": "absolute",
      "source": "auto",
      "value": 0.866,
      "unit": "fraction",
      "definition": "Sum of all measured product Faradaic efficiencies (H2 + CO + C2H4 + C2H5OH).",
      "uncertainty": {
       "sigma": 0.02,
       "unit": "fraction"
      }
     },
     {
      "name": "partial_current_density.C2H4",
      "kind": "absolute",
      "source": "auto",
      "value": -64.4,
      "unit": "mA/cm2",
      "definition": "Product-specific current density for C2H4 (FE_C2H4 * total current density).",
      "uncertainty": {
       "sigma": 2.5,
       "unit": "mA/cm2"
      }
     },
     {
      "name": "partial_current_density.CO",
      "kind": "absolute",
      "source": "auto",
      "value": -22.9,
      "unit": "mA/cm2",
      "definition": "Product-specific current density for CO (FE_CO * total current density).",
      "uncertainty": {
       "sigma": 1.2,
       "unit": "mA/cm2"
      }
     }
    ]
   }
  ]
 },
 "attribution": {
  "contributors": [
   {
    "name": "Example PI",
    "role": "data_owner",
    "affiliation": "LBNL"
   },
   {
    "name": "Example Curator",
    "role": "curated_record"
   }
  ],
  "produced_by": {
   "group": "Example PI group",
   "organization": "Lawrence Berkeley National Laboratory"
  }
 },
 "tags": [
  "lbnl-cu-au",
  "co2rr-flowcell"
 ]
}
```

Notes on this example:

- `sample_id` is the identifier the source gives one specimen or, for a calculation, one model (the same structure and settings); if the source gives none, leave it out and invent none. Here the specimen is the electrode `GDE-CuNP-2025-042`. Every other record of that specimen repeats it and needs no `same_sample_as`. A material name, formula, cell line, strain, catalog number or batch code is not a `sample_id`: `CuNP-batch-2025-07` stays in `sample.material.identifiers`. Specimens prepared from one batch, pieces of one object, and samples prepared separately from one material, strain or rock are different specimens: never `same_sample_as`, and linked only by a relation their source states ([Links](Links)).
- The four Faradaic efficiencies add up to 0.866. The block does not say why, so the validator adds a note. In your own record say what is missing: `"completeness": {"quantified": "major_components_only", "unquantified": ["formate"]}` beside `descriptors` ([Descriptors](Descriptors), section 2b).
- The record has no `links`, because its source states no relation to another record. When a source states one, write it once, on the record the relation names. A comparison the source assigns goes on the record that uses the reference, for example `{"rel": "intended_comparison_target", "target": "<the reference record_id>", "basis": "matched_operating_conditions", "notes": "<the passage that assigns the comparison>"}` ([Links](Links)).
- The files of this example are not available here, so each `sha256` is `not_available`. For a file you hold, write the SHA-256 of its bytes, 64 hexadecimal characters (`shasum -a 256 <file>`). A cited paper whose file you do not hold takes `not_available_literature_source`. Never zeros.
- `tags` are an optional convenience, and a record without them is complete. `lbnl-cu-au` names a set of records; `co2rr-flowcell` only repeats the reaction and the cell, which their own fields already say, so a new record leaves such a tag out ([Record-Overview](Record-Overview#tags-an-optional-convenience)).

## When the source does not report something

- **Temperature**: state it as the source states it, and never fill in a default. A temperature the source does not give is `temperature_K: null` with `temperature_basis: "not_reported"`; "room temperature" in the source is `298.15` with `temperature_basis: "room_temperature"`. For a calculation, only an electronic energy with no thermal correction (or a 0 K enthalpy that adds only the zero-point energy) takes `temperature_K: 0`, without a `temperature_basis`; molecular dynamics, Monte Carlo and microkinetic results, and free energies, take the temperature the source states, or `null` with `"not_reported"`. Never apply this to a measured value.
- **Sample form, source of the material, environment, technique**: `not_reported` in `sample.sample_form`, `sample.material.provenance`, `context.environment` or `system.technique` when a paper is silent. The record is accepted with a warning, so the gap stays visible. One exception: a performance record with `environment: not_reported` is held and not published. A rate, a current or a product analysis of the running reaction is `operando` by definition, even when the paper never uses the word; if the paper does not let you tell whether the reaction was running, the record is a characterization with `not_reported` ([Context](Context), 3.1). For your own data, ask whoever made the sample or the measurement and write the answer ([Sample](Sample), "When nobody says").
- **The potential or current of a hold**: the setpoint is `null` with `setpoint_basis: "not_reported"`; a range the source gives goes in `context.electrochemistry.notes` ([Context](Context), "When the source does not give the setpoint").
- **Acquisition dates**: only `created_utc` is required; omit `acquired_*` rather than inventing placeholders (placeholders are rejected).
- **Instrument unknown** (literature): omit `instrument_name` rather than writing "unknown" — `system.domain` + `technique` suffice.
- **Potential** (a run at fixed current whose source reports only the current): `potential_vs_RHE {value_V: null, rhe_basis: "not_reported"}` with the complete cell description. Never a potential the source states for a model or another experiment (Context, "When the source reports only the current").
- **Functional** (a calculation from a paper that does not name it): `computation.method.functional_name: "not_reported"`. Read this calculation's methods and the supporting information first: `not_reported` is right only when they name no functional (and likewise for the code).

## The 10 mistakes that reject most first records

1. Alias units (`mA_cm-2`, `V_vs_RHE`) — canonical is slash-form: `mA/cm2`, `V_RHE` (Decision A).
2. Alias product tokens (`acetate`, `HCOOH`, `C3H7OH`) — canonical is formula-style: `CH3COO`, `HCOO`, `n_C3H7OH` (Decision B). A product the list does not name is its molecular formula: `production_rate.CO2`.
3. FE values in percent (91.0) — FE is a fraction (0.91).
4. `generated_utc`/`generated_by`/`label` on individual descriptors — they belong at the `outputs[]` level.
5. Inventing fields in locked blocks — instrument/station specifics go in `system.configuration` (the open namespace).
6. Positive cathodic currents — IUPAC signed convention: reduction currents are NEGATIVE (ADR-001).
7. No producer. `attribution.produced_by {group, organization}` names who produced the result: your group for your own work, the authors' group for a paper. The server stamps `uploaded_by`, which only says who deposited the record.
8. A calculation typed as a measurement. A DFT, molecular-dynamics or microkinetic result, including one taken from a paper, has `system.domain: computational`, `context.environment: in_silico`, a model `sample_form`, `provenance: theoretical` and `computation.method` (Record-Overview, "Measurement or calculation, where it came from, and who produced it").
9. Numbers from a paper under another source type. Values taken from a publication, its figures or its public data make the record `source_type: literature`; any other paper the record mentions is cited with its `relation` (`reports_this_work` or `reference`).
10. The code of a calculation in `system.instrument`. The code and its version live only in `computation.method.code` and `code_version`; the computer goes in `system.facility`.

## Non-electrochemistry records

The `context` block requires only `environment` and `temperature_K`; `electrochemistry` is an optional part of it. An ex-situ XAS pellet record uses `sample_form: pellet`, dilution in `sample.composition` (`CuO_wt_fraction: 0.01`), thickness in `sample.geometry`, atmosphere in `context.thermodynamics`, and no electrochemistry at all. `GET /portal/api/examples` lists complete, valid records from other sciences; start from the nearest one.
