# 13pylabel

A Python pipeline that reads a card catalog CSV, encodes identity and pricing data into QR codes per card, and renders an Avery 6572 label sheet PDF for printing on a CUPS-registered laser or inkjet printer (Path C).

- [Implementation](Implementation) -- CLI reference, CSV schema, QR payload, label layout, Avery specs
- [Decisions](Decisions) -- Key choices made during POC, with rationale
- [Deferred](Deferred) -- Items out of scope for POC, tracked for future work
- [Requirements](Requirements) -- Tracked requirements with status and traceability
- [Tests](Tests) -- Test cases with REQ traceability and status

Background: [Physical Collection QR Label Pipeline](https://github.com/dennislwm/20playradar.wiki/blob/master/radar/techniques/PhysicalCollectionQRLabelPipeline.md) covers the full technique including all four printer paths and design rationale.
