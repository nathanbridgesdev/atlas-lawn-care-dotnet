# Atlas Lawn Care Scheduling: Product Brief

Atlas Lawn Care Scheduling is a multi-tenant scheduling app for lawn care companies. Each company is a tenant, and its users see only their own company's data.

## v1 features

Refer to features by number in issues (for example, "F5").

- **F1. Tenant onboarding.** The login page offers company sign-up and employee sign-up. Company names are unique across Atlas. Employees (owners, schedulers, crew leads and crew members) must enter a valid company name to sign up under, and each has their own login. Employees pick their role at sign-up. It is recorded as a label only, because v1 has no role permissions: everyone can see and edit everything within their own company. Known gap: anyone who knows a company's name can join it. This is accepted while the app is not live and will change in a later version.
- **F2. Customers and properties.** Each customer has one property in v1; a later version will allow more. A property has an address, lot size and notes (such as a gate code or a dog in the yard).
- **F3. Service catalog.** Each tenant has its own catalog (such as mowing, edging, fertilizing and aeration). Each service has a default duration and price. Prices show everywhere a service appears. Price changes apply to future visits, including those already generated, but never to past visits.
- **F4. Crews.** Tenants name crews freely. Names are unique within the tenant. A crew can be renamed at any time. Visits link to the crew ID, so a rename does not break them. A completed visit keeps the crew name from the time it was completed, even if the crew is renamed later. Upcoming visits show the crew's current name. Crews are archived, never deleted.
- **F5. Recurring visits.** A schedule combines a property, a service, a frequency, a start date and an optional end date. Frequencies are weekly, every 2 weeks, monthly and one-off. The system generates the visits, which have a date but no time of day. Editing a schedule updates its future visits, including those already generated, but does not overwrite visits that were changed individually. Ending it deletes visits after the end. Past visits never change in any way, including price.
- **F6. Crew assignment.** Visits start as "unassigned", and anyone in the company can assign a crew to a one-off visit, a whole recurring schedule or a single visit within one. Each crew is capped at 15 visits per day, and the app blocks assignments beyond that. If a recurring schedule would exceed the cap, the extra visit is still created, but left unassigned and flagged for someone to place. A later version will allow an override.
- **F7. Weekly calendar.** The calendar shows the week by crew. Visits are rescheduled by drag and drop.
- **F8. Visit status.** A visit starts as Scheduled, then becomes Completed, Skipped (with a reason) or Rescheduled. Rescheduling creates a new visit and keeps the original in the history with "rescheduled" added to its title. The original can't be completed and doesn't count toward the crew's cap.
- **F9. Feature flags.** Features can be turned on or off per tenant through a separate flag service, built in Phase 2. Phase 1 is not released to customers.

## Out of scope for v1

Billing and payments, route optimization, weather rescheduling, SMS or email notifications, and native mobile apps.

## Planned for v2

- **Role-based permissions**, using the roles recorded in F1 and adding a company admin role for each tenant.
- **Homeowner portal**, with invite-only sign-up, visit history, profile and homeowner-level isolation. Cards are entered only through Stripe's hosted form; Atlas keeps only the token and last 4 digits.

## Open questions

**Onboarding (F1)**
1. Are password reset emails allowed, given that email notifications are out of scope?
2. Can one person belong to more than one company with the same login?

**Customers, services and pricing (F2, F3)**

3. Can duration and price be overridden per property or visit, for example by lot size?

**Crews and capacity (F4, F6)**

4. Are employees assigned to crews, and can one person be on several?
5. What happens to an archived crew's future visits, and can its name be reused?

**Visits and calendar (F5, F7, F8)**

6. How far ahead are visits generated?
7. What does "monthly" mean: the same date or the same weekday? What happens on the 31st?
8. Can dragging move a visit to another crew as well as another day? Does it move one visit or the whole series?
9. Are skip reasons free text or a fixed list?

**Delivery (F9, v2)**

10. What does each phase cover, and which features need flags?
11. Do crews need to use the web app on phones in v1, given that native apps are out of scope?
12. v2 stores cards, but charging them is not listed. Is billing also part of v2?
