# Spec Delta

## Purpose

Lets borrowing institutions ask to borrow artworks from the museum for an exhibition, and decides which requests the museum accepts for consideration.

## ADDED Requirements

### Requirement: Submit a loan request
The system SHALL allow a borrower to submit a loan request that names the borrower, the artworks it wants to borrow and the opening date of the exhibition. An accepted request SHALL be recorded as pending a decision.

#### Scenario: Eligible borrower submits a request in time
- **WHEN** a museum submits a request for an artwork, for an exhibition opening 45 days after the request arrives
- **THEN** the system records the request as pending a decision

### Requirement: Only eligible kinds of borrower
The system SHALL accept loan requests only from museums, foundations and public institutions. It SHALL refuse a request from any other kind of borrower and SHALL tell the borrower why.

#### Scenario: Foundation submits a request
- **WHEN** a foundation submits a loan request that arrives in time
- **THEN** the system records the request as pending a decision

#### Scenario: Public institution submits a request
- **WHEN** a public institution submits a loan request that arrives in time
- **THEN** the system records the request as pending a decision

#### Scenario: Private collector submits a request
- **WHEN** a borrower that is not a museum, a foundation or a public institution, such as a private collector or a company, submits a loan request
- **THEN** the system refuses the request
- **AND** tells the borrower that only museums, foundations and public institutions can borrow artworks

### Requirement: Minimum notice before the exhibition opens
The system SHALL accept a loan request only if it arrives at least thirty days before the exhibition opening date. It SHALL refuse a later request and SHALL tell the borrower why.

#### Scenario: Request arrives exactly thirty days before the opening
- **WHEN** an eligible borrower's request arrives thirty days before the exhibition opening date
- **THEN** the system records the request as pending a decision

#### Scenario: Request arrives twenty-nine days before the opening
- **WHEN** an eligible borrower's request arrives twenty-nine days before the exhibition opening date
- **THEN** the system refuses the request
- **AND** tells the borrower that requests must arrive at least thirty days before the exhibition opens
