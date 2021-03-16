This document is a work in progress for describing the API changes to the Submissions Service between the initial closed preview up to the initial public release.

# Environment URLs

The public release will include Test and Production URLs that differ from the closed preview environments.

- TBC

# Auth process

The process for acquiring access tokens is changing slightly.

- TODO: [AB#32498] /identity is now on the same base URL as the rest of the API
- TBC: tokens now expire?
  - if a 401 is received, the client should just about turn adn try to get a new token with its credentials
- TBC: How to get credentials?
  - Directory UI work is under consideration to achieve this.

# Submissions Schema

- TODO: [AB#32470] Sample AgeAtDonation values are now expected as an ISO 8601 Duration
- EXPAND: PreservationType
  - depends on StorageTemperature
- EXPAND: ExtractionProcedure
  - depends on MaterialType

# Other process changes

# Reference Data values

- EXPAND: Ontology Terms

# Backward Compatibility
TODO:
- `StorageTemperature`
  - **Concept**: We want to accept older `StorageTemperature` values and map them to the newer `StorageTemp` + `PreservationType` values
  - **Implementation**: This should be done in the Submissions Processing worker (e.g. `SampleValidationService`)
  - **Data**: See AB#32516

- `MaterialType`
  - **Concept**: We want to accept older MaterialTypes values and map them to the newer `MaterialType` + `PreservationType` values
  - **Implementation**: This should be done in the Submissions Processing worker (e.g. `SampleValidationService`)
  - **Data**: See AB#32517