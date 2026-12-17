# Proposal

## Why

The other changes refer to people with different roles, such as the head of the registrar's office and the conservator. The system needs to know who its users are and what role each has. Staff also need to keep a loan's papers together with the loan.

## What Changes

- The system has named users, each with one role: head of the registrar's office, registrar's office staff, curator, conservator or director.
- Today that is ten people: the head, three registrar's office staff, four curators, one conservator and the director.
- Each user signs in as themselves, so the system knows their role.
- Several users can work in the system at the same time.
- Users can attach documents to a loan and see the documents attached to it.

## Capabilities

### New Capabilities

- `users`: Who can use the system, their roles, signing in, and working at the same time.
- `loan-documents`: Attaching documents to a loan and seeing them.

### Modified Capabilities

None. There are no main specs yet.

## Impact

- Gives a role to the people named in `add-loan-requests` (head of the registrar's office) and `add-loan-return-and-condition` (conservator).
- Borrowers are not in this user list, but other changes have borrowers using the system. This is still open.
- The committee in `add-loan-extensions` is not defined here. This is still open.

## Rollback Plan

Turn off document attachments. Documents already attached are kept but hidden. Users and roles stay, because other changes depend on them.
