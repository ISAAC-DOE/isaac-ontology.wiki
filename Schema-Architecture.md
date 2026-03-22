# ISAAC Record v1.05 Architecture

The following diagram visualizes the structural relationships and field types of the ISAAC AI-Ready Record.

```mermaid
classDiagram
    direction LR
    
    %% Core Record
    class Record {
        +String record_id
        +String isaac_record_version
        +String record_type
        +String record_domain
        +Object timestamps
    }

    %% Top Level Blocks
    class Sample["Sample (Material)"]
    class System["System (Infrastructure)"]
    class Context["Context (Environment)"]
    class Measurement["Measurement (Observations)"]
    class Descriptors["Descriptors (Knowledge)"]
    class Assets["Assets (Files)"]
    class Links["Links (Graph)"]

    Record *-- "1..*" Sample : contains
    Record *-- "1" System : uses
    Record *-- "0..1" Context : condition
    Record *-- "0..1" Measurement : observes
    Record *-- "1" Descriptors : claims
    Record *-- "0..*" Assets : references
    Record *-- "0..*" Links : relates_to

    %% Sample Structure
    class Sample {
        +Object material
        +String sample_form
        +Object composition
        +Object geometry
    }

    %% System Structure
    class System {
        +String domain
        +Object facility
        +Object instrument
        +Map configuration
    }

    %% Measurement Structure
    class Measurement {
        +Object qc
        +Object processing
    }
    class Series {
        +String series_id
    }
    class Channel {
        +String name
        +String unit
        +Enum role
    }
    Measurement *-- "1..*" Series
    Series *-- "1..*" Channel

    %% Descriptor Structure
    class Feature {
        +String name
        +Enum kind
        +Any value
        +String unit
        +Object uncertainty
    }
    Descriptors *-- "1..*" Feature

    %% Asset Structure
    class Asset {
        +String asset_id
        +Enum content_role
        +String uri
        +String sha256
    }
    Assets *-- Asset
    
    %% Link Structure
    class Link {
        +Enum rel
        +String target_id
        +String basis
    }
    Links *-- Link
```

## Legend
*   **`*--`**: Composition (Part-of relationship)
*   **1..***: One or more
*   **0..1**: Optional
