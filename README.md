

https://github.com/user-attachments/assets/52b34646-73c8-4d8e-b95c-bacff8fe3bfb



# Real Estate Lead Capture, Nurture & Appointment System (GoHighLevel)

> **Portfolio / demo project - not client work.** Built and tested in a GoHighLevel trial account using sample leads and a test email address. No real prospects or client data are shown.

A five-workflow CRM automation built in **GoHighLevel (GHL)** that takes a real estate enquiry from form submission through qualification, pipeline tracking, email nurturing, appointment booking, no-show recovery, and stale-lead re-engagement.

## The Problem

Real estate agents lose leads when follow-up is slow, manual, or inconsistent. A new enquiry needs to be acknowledged immediately, qualified by budget, assigned to an agent, tracked in a pipeline, and followed up until it either books a consultation or goes cold.

## What the System Does

1. A visitor submits the **Real Estate Lead Capture** form (name, phone, email, target budget).
2. The lead is assigned an owner, an agent follow-up task is created, and a welcome email is sent.
3. The lead is **qualified by target budget** into one of four branches and tagged accordingly.
4. An **opportunity** is created in the *Real Estate Sales Pipeline* and the lead is handed to the nurture workflow.
5. A **3-email nurture sequence** runs and moves the deal to *Nurturing / Follow-Up*.
6. When the lead **books a consultation**, the deal moves to *Appointment Booked* and a confirmation email is sent.
7. If the lead **doesn't show up**, the deal moves to *No Show* and a reschedule email is sent.
8. Leads that finish nurturing without booking are re-engaged later and marked *Stale / Unresponsive*.

## Architecture

```mermaid
flowchart TD
    A[Lead Capture Form] --> B[WF1: Intake & Qualification]
    B --> C{Target Budget}
    C -->|750k+| D1[High-Value Lead]
    C -->|500k-750k| D2[Medium-Value Lead]
    C -->|300k-500k| D3[Standard Lead]
    C -->|Not specified| D4[Budget Not Specified]
    D1 & D2 & D3 & D4 --> E[Create / find pipeline opportunity]
    E --> F[WF2: Nurture & Follow-Up]
    F -->|Lead books| G[WF3: Appointment Booked]
    F -->|Sequence ends, no booking| I[WF5: Stale Lead Reactivation]
    G -->|Marked No Show| H[WF4: No-Show Recovery]
```

## The Five Workflows

| # | Workflow | Trigger | What it does |
|---|---|---|---|
| 1 | **Lead Intake & Qualification** | Form submitted | Assigns owner, creates a 1-day follow-up task, sends a welcome email, clears old budget tags, routes by budget into 4 branches, tags the lead, creates/finds the opportunity, and enrolls the lead in the nurture workflow |
| 2 | **Lead Nurture & Follow-Up** | Added from Workflow 1 | Tags `nurture-active`, moves the deal to *Nurturing / Follow-Up*, sends a 3-email sequence, then swaps the tag to `nurture-completed` |
| 3 | **Appointment Booked & Reminders** | Appointment booked on the *Real Estate Consultation* calendar | Tags `appointment-booked`, moves the deal to *Appointment Booked*, sends a confirmation email and reminder email(s) |
| 4 | **No-Show Recovery** | Appointment status changed to *No Show* | Tags `no-show`, moves the deal to *No Show*, sends a reschedule email |
| 5 | **Stale Lead Reactivation** | Tag `nurture-completed` added | Waits 14 days, skips contacts who already booked, otherwise moves the deal to *Stale / Unresponsive*, tags `stale-lead`, and sends a re-engagement email |

### Design details

- **Data hygiene:** previous budget tags are cleared before new ones are applied, so a lead who resubmits the form with a different budget doesn't carry conflicting tags.
- **Budget routing:** a custom single-select field (*Target Budget*) drives four branches - High-Value (`$750k+`), Medium-Value (`$500k-$750k`), Standard (`$300k-$500k`), and a fallback for unspecified budgets.
- **Pipeline synchronization:** *Find Opportunity* and *Go To* steps make sure each branch ends up with one opportunity in the right stage, owned by the assigned agent.
- **Workflow handoffs:** workflows pass leads to each other using enrollment actions and tags, instead of one very large workflow.

## Screenshots

### Workflows overview
![All five workflows published](screenshots/01-workflows-overview.png)

### Lead intake & qualification (Workflow 1)
![Workflow 1: form trigger, owner assignment, task, welcome email, budget routing and pipeline opportunity](screenshots/02-intake-workflow.png)

### From form to welcome email
![Lead form and the welcome email it triggers](screenshots/06-form-to-welcome-email.png)

### Pipeline
![Real Estate Sales Pipeline](screenshots/03-pipeline-board.png)

### Contact timeline
Tags, nurture emails, booking and pipeline stage on one contact.

![Contact timeline](screenshots/05-contact-timeline.png)

### Nurture sequence (Workflow 2)
Wait steps are set to 1 minute for demonstration.

![Nurture workflow](screenshots/04-nurture-workflow.png)

## Testing

Tested end to end with sample leads and a test email address.

| Area | Result |
|---|---|
| Form submission triggers Workflow 1 | Verified (execution log) |
| Owner assignment, follow-up task, tagging | Verified |
| Pipeline opportunity created and moved between stages | Verified |
| Hand-off from Workflow 1 to Workflow 2 | Verified (execution log) |
| Welcome email delivered | Verified |
| 3 nurture emails delivered | Verified |
| `nurture-completed` tag applied at end of nurture | Verified |
| Appointment booking: stage move, tag, confirmation email | Verified |
| No-show: stage move, tag, reschedule email | Verified |
| Budget branches | Standard and High-Value branches verified with sample leads; the Medium-Value and unspecified-budget branches were not individually verified |

### A bug found during testing

While reviewing the *Stale Lead Reactivation* enrollment history, I noticed that a lead who had **already booked a consultation** was still waiting in the 14-day timer. When the timer ended, the workflow would have moved that lead to *Stale / Unresponsive* and sent a "we haven't heard from you" email, even though they had booked.

**Fix:** an If/Else step after the wait (`Tags includes appointment-booked`) now ends the workflow for booked leads. Everyone else continues through the original logic.

![Stale lead workflow with the new exit check for booked leads](screenshots/07-stale-lead-fix.png)

## Limitations

This is a demonstration project, and some behavior is deliberately simplified or not yet verified:

- **Shortened waits.** The nurture workflow uses 1-minute waits between emails so the full sequence can be demonstrated. A real deployment would use days.
- **Not tested:** the *Stop on Response* rule in the nurture workflow (configured, but not exercised), the appointment reminder email, the 14-day path of the stale-lead workflow, and the Medium-Value and unspecified-budget branches.
- **Trial account, sample data.** All contacts are test records. The opportunity values in the screenshots are sample values.
- **No workflow export.** GHL workflows can't be exported as importable JSON the way n8n workflows can, so this project is documented with screenshots and descriptions rather than a downloadable file.
- **Email deliverability** was only checked with a Gmail test address (messages from some senders landed in the Promotions tab).

## Tools

GoHighLevel (workflows, forms, pipelines, calendars, custom fields, tags, tasks, email) · Conditional branching · CRM automation · Appointment scheduling

## Demo Video

A short walkthrough of the system, from form submission to booking and no-show recovery:

[![Watch the demo video](video/demo-thumbnail.png)](https://github.com/Khayest/ghl-real-estate-automation-architecture/raw/main/video/GHL-portfolio-video.mp4)

**Click the image to play the demo video (1 min 41 s).**

