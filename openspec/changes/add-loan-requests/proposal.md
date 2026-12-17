# Proposal

## Why

Other institutions ask to borrow artworks from the museum for their exhibitions. The registrar's office needs a system that records these loan requests, accepts them only from the kinds of borrowers the museum lends to and only when they arrive in time, and has the head of the registrar's office approve or reject each one.

## What Changes

- Borrowers can submit a request to borrow one or more of the museum's artworks for an exhibition.
- Only museums, foundations and public institutions can submit a loan request. Requests from any other kind of borrower are not accepted.
- A request must arrive at least thirty days before the exhibition opens. Later requests are not accepted.
- The head of the registrar's office approves or rejects every loan request. No one else can decide on a loan.

## Capabilities

### New Capabilities

- `loan-requests`: Submitting a request to borrow artworks: who may submit one, what it contains, and how far ahead of the exhibition it must arrive.
- `loan-decisions`: Approving or rejecting a loan request, and who is allowed to do it.

### Modified Capabilities

None. There are no existing specifications.

## Impact

- New system: there is no existing code, API or data to change.
- Users: borrowing institutions, which submit requests, and the head of the registrar's office, who decides on them.
