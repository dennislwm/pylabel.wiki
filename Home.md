# Get Started with `13pylabel`

A Python pipeline that reads a card catalog CSV, encodes identity and pricing data into QR codes per card, and renders an Avery label sheet PDF for printing on a CUPS-registered printer. This wiki triages requirements, architectural decisions, conventions, and test cases for the project.

- [Requirements](Requirements) -- Tracked requirements with ID, status, and traceability
- [Decisions](Decisions) -- Architectural Decision Records (ADRs) index
- [Conventions](Conventions) -- Code-level and implementation decisions; flat reference table
- [Tests](Tests) -- Test cases with REQ traceability and status
- [Deferred](Deferred) -- Detailed specs for deferred requirements with "Add when:" triggers
- [Implementation](Implementation) -- CLI reference, CSV schema, QR payload, label layout, Avery specs

Background: [Physical Collection QR Label Pipeline](https://github.com/dennislwm/playradar/wiki/PhysicalCollectionQRLabelPipeline) covers the full technique including all four printer paths and design rationale.
