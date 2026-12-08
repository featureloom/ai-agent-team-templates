# INV-21 · A customer with an invoice seven days overdue gets one reminder email

This plan is an example. The project, the plan key and every detail are fictional.

## Context

The invoicing service sends an invoice by email when it is issued. Nothing happens afterwards when the customer does not pay. This plan waits for no other plan.

## Goal

A customer whose invoice is seven days overdue gets one polite reminder, so the accounts team does not have to write it by hand.

## Scope

**In scope**

- A daily job that finds unpaid invoices at least seven days past their due date that have had no reminder.
- One reminder email for each such invoice, from the existing email template folder.
- A mark on the invoice that the reminder was sent.

**Out of scope**

- A second reminder or any later step.
- Invoices that fell due before the job was switched on.
- Changes to how an invoice is marked as paid.
- The design of the existing invoice email.

## Steps

1. Add a field to the invoice that holds the date the reminder was sent.
2. Write the query for unpaid invoices at least seven days overdue, without that date and due on or after the day the job was switched on.
3. Add the reminder template with the invoice number, the amount and the due date.
4. Add the daily job that runs the query, sends the email and sets the date.
5. Add tests for the query and for the job.

## Acceptance criteria

- An unpaid invoice that is seven days past its due date gets one reminder email on the next daily run.
- If a daily run is missed, the invoice gets its reminder on the next run that happens.
- The same invoice gets no second reminder on later runs.
- A paid invoice, or one that is six days overdue, gets no email.
- An invoice that fell due before the job was switched on gets no email, however long it is overdue.
- The email shows the invoice number, the amount with its currency and the due date.
- The existing tests still pass.

## Definition of done

The new tests and the existing ones pass, the change is on its own branch, and the report lists each acceptance criterion with what was seen.

## Open choices

The hour of the daily run is not set. Recommended default is early morning in the time zone of the accounts team.
