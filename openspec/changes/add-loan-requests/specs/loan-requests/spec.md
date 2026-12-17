# Spec Delta

## Purpose

Lets museums, foundations and public institutions ask to borrow the museum's artworks for an exhibition.

## ADDED Requirements

### Requirement: Submit a loan request
The system SHALL let a borrower submit a loan request that names the borrower, the artworks and the exhibition opening date. The system SHALL record an accepted request as pending a decision.

#### Scenario: Museum submits a request in time
- **GIVEN** a museum and an exhibition that opens in 45 days
- **WHEN** the museum submits a loan request
- **THEN** the system records the request as pending a decision

### Requirement: Only eligible borrowers
The system SHALL accept loan requests only from museums, foundations and public institutions. It SHALL refuse any other borrower's request and say why. A refused request SHALL NOT await a decision.

#### Scenario: Foundation submits a request
- **GIVEN** a foundation and an exhibition that opens in 45 days
- **WHEN** the foundation submits a loan request
- **THEN** the system records the request as pending a decision

#### Scenario: Public institution submits a request
- **GIVEN** a public institution and an exhibition that opens in 45 days
- **WHEN** the public institution submits a loan request
- **THEN** the system records the request as pending a decision

#### Scenario: Private collector submits a request
- **GIVEN** a private collector
- **WHEN** the collector submits a loan request
- **THEN** the system refuses the request
- **AND** says that only museums, foundations and public institutions can borrow artworks

### Requirement: Thirty days' notice
The system SHALL accept a loan request only if it arrives at least thirty days before the exhibition opens. It SHALL refuse a later request and say why. A refused request SHALL NOT await a decision.

#### Scenario: Request arrives thirty days before the opening
- **GIVEN** a museum and an exhibition that opens in 30 days
- **WHEN** the museum submits a loan request
- **THEN** the system records the request as pending a decision

#### Scenario: Request arrives twenty-nine days before the opening
- **GIVEN** a museum and an exhibition that opens in 29 days
- **WHEN** the museum submits a loan request
- **THEN** the system refuses the request
- **AND** says that requests must arrive at least thirty days before the opening
