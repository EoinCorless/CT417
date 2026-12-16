# ADR-001 — Extract a VisitService interface

## Context

CR-01 (#1) requests the ability to "allow for a vet to be assigned to 
an existing or new visit. The assigned staff should be saved and 
should be viewable by other staff."

Currently, VisitRestController and VetRestController
both depend on ClinicService, which exposes 28 methods.

VisitRestController only requires Visit-related operations.
The broad interface exposes unrelated responsibilities
to the controller.

Related architecture review/issue: #11

## Decision
Extract the five existing Visit service method declarations
into a dedicated VisitService interface. ClinicService should 
extend VisitService, allowing the existing ClinicServiceImpl to
remain unchanged. VisitRestController will depend on VisitService
instead of ClinicService.


Implementing vet assignment is not in scope.

## Alternatives considered

1. Retain ClinicService:
   Avoids migration costs but retains the broad controller
   dependency.

## Consequences

Expected benefits:
- Reduced controller dependency surface from 28 to 5 methods.
- Improved cohesion of the Visit service interface.
- Clearer boundary for future Visit-related changes.

Expected drawbacks:
- An additional interface must be maintained.

Observed benefits:
- Reduced controller dependency surface from 28 to 5 methods.
- Clearer boundary for future Visit-related changes.

Observed Drawbacks:
- Additional work required to create + maintain new interface


#Notes after architecture update
- JDK 11 Maven verification: 169 tests passed, with zero
  failures, errors or skipped tests.
- Docker image built successfully.
- Before and after GET /petclinic/api/visits returned
  HTTP 200 and 4 visits.
- Before and after GET /petclinic/api/vets returned
  HTTP 200 and 6 veterinarians.
- The observed response contents matched.
- No changes to the existing test suite were required.
