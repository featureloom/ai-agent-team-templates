# INV-22 · Invoices can be found by customer name

This plan is an example. The project, the plan key and every detail are fictional.

## Context

The invoice list can be filtered by date and by status. The accounts team finds a customer's invoices by scrolling. This plan waits for no other plan.

## Goal

A person on the accounts team types part of a customer's name and sees that customer's invoices, without leaving the invoice list.

## Scope

**In scope**

- A search field above the invoice list.
- Matching on the customer name, ignoring upper and lower case.
- Working together with the existing date and status filters.

**Out of scope**

- Search by invoice number, amount or any other field.
- Changes to the columns or the order of the list.
- A separate search page.

## Steps

1. Add a name parameter to the endpoint that returns the invoice list.
2. Filter by customer name in the query, case-insensitive, on any part of the name.
3. Add the search field to the list and send the parameter when the person stops typing.
4. Keep the date and status filters applied while searching.
5. Add tests for the endpoint with and without the other filters.

## Acceptance criteria

- Typing part of a customer's name shows every invoice whose customer name contains it, and no other invoice.
- Upper and lower case give the same result.
- With a status filter on, the search returns only invoices with that status.
- With a date filter on, the search returns only invoices from that period.
- Clearing the field brings back the list as it was before.
- A name that matches nothing shows an empty list with a short message, not an error.
- The existing tests still pass.

## Definition of done

The new tests and the existing ones pass, the change is on its own branch, and the report lists each acceptance criterion with what was seen.

## Open choices

How long the field waits after the last keystroke is not set. Recommended default is 300 milliseconds.
