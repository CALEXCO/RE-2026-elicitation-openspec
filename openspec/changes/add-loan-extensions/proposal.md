# Proposal

## Why

Borrowers sometimes need artworks for longer than first agreed. The museum needs clear limits on extensions and a committee decision on each one.

## What Changes

- A borrower can ask to extend an approved loan.
- Each loan can have only one extension request.
- An extension adds at most three months to the return date.
- The request must arrive at least thirty days before the return date.
- The committee approves or rejects each extension. Approval moves the return date.

## Capabilities

### New Capabilities

- `loan-extensions`: Asking for, limiting and deciding on extensions to an approved loan.

### Modified Capabilities

None. The head of the registrar's office still decides new loan requests (`loan-decisions`, in the `add-loan-requests` change). Extensions are decided by the committee.

## Impact

- Depends on `add-loan-requests`: an extension applies to an approved loan.
- Needs each approved loan to have a return date. `add-loan-requests` does not record one yet.
- Users: borrowers, who ask for extensions, and the committee, which decides them.

## Rollback Plan

Turn off extension requests. Loans keep their current return dates. Pending extension requests are closed without a decision. No other behaviour changes.
