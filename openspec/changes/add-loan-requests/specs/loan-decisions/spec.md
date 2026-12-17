# Spec Delta

## Purpose

Lets the head of the registrar's office decide whether the museum lends the artworks in each loan request, and keeps everyone else from making that decision.

## ADDED Requirements

### Requirement: Head of the registrar's office decides every loan
The system SHALL allow the head of the registrar's office to approve or reject a loan request that is pending a decision. The system SHALL record the decision on the request.

#### Scenario: Head of the registrar's office approves a request
- **WHEN** the head of the registrar's office approves a pending loan request
- **THEN** the system records the request as approved

#### Scenario: Head of the registrar's office rejects a request
- **WHEN** the head of the registrar's office rejects a pending loan request
- **THEN** the system records the request as rejected

### Requirement: No one else decides on a loan
The system SHALL NOT allow anyone other than the head of the registrar's office to approve or reject a loan request.

#### Scenario: Another staff member tries to approve a request
- **WHEN** a museum staff member who is not the head of the registrar's office tries to approve or reject a pending loan request
- **THEN** the system refuses the action
- **AND** the request stays pending a decision

### Requirement: A decision is final
The system SHALL allow a decision only on a request that is pending a decision. A request that has been approved or rejected SHALL NOT be decided again.

#### Scenario: Deciding a request that was already rejected
- **WHEN** the head of the registrar's office tries to approve a request that was already rejected
- **THEN** the system refuses the action
- **AND** the request stays rejected
