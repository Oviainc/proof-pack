# Proof Pack

**A local-first job evidence pack builder for trades and service teams: packs written in English, French and Spanish, an interface in 76 languages, no account, no subscription.**

**Live tool:** https://oviainc.github.io/proof-pack/

![Workflow: record the job, checklist and photo references, signed pack out](assets/workflow.svg)

![Preview of the tool: a stylised pack page with checklist lines and a sign-off line](assets/preview.svg)

## What we built

We built this tool for the gap every trade and service team knows well: the work is done well, and months later someone asks what exactly was done, on which day, and whether the client agreed it was finished. Memory answers badly. A pack built while the work happens answers in one page.

With this tool, we:

- Open on a **fictional demo business**, Verano Studio, whose demo jobs in English, French and Spanish sit under a plainly labelled banner, so the checklists, photo references, notes and sign-off already have something to work on; one click clears the demo permanently and starts empty
- Open a **job record** for every job: client name, job title, job date, an address or place line, a status, and the language the pack will print in
- Work a **dated checklist** on each job: every item carries a label and a done flag, checking an item stamps the date it was checked, and unchecking it clears that date, so the list shows when each step was actually finished, not when the list was written
- Keep **photo references** on the job: a file name and a short note per photo, so the pack points at the exact picture that proves the step
- Add **dated notes** as the job unfolds: what was found, what changed, what the client asked for, each note carrying its own date
- Record the **client sign-off** on the job itself: the client name and the date, captured when the client signs off, and printed as the closing line of the pack
- Record the **sign-off result** on the same record: accepted, accepted with reservations, or not accepted, printed on the pack beside the signature, so a signed pack states what the client actually agreed, not only that they signed
- Keep **reservations** on the job: every item the client accepts only with a fix still to come, one line each with the date it is to be cleared by, and a cleared stamp with its own date once the fix is done, printed in the pack between the notes and the sign-off
- Read **open reservations by due date** in a Reservations by due date view: every reservation still open grouped as overdue, due in the next 7 days, due later, or carrying no clear-by date, each group with its share of all open reservations, read from the clear-by dates already on the record, so the fix that is already late is a number on the page, not a surprise in a later argument
- Read **jobs by client** in a Jobs by client view: every client grouped with their job count and share of all jobs, how many of their packs are signed, and how many reservations are still open for them, read from the client name already on each job, so the client still waiting on a signature or a fix is a number on the page, not a memory; a job with no client written on it stands in its own group, never silently dropped
- Read **jobs by status** in a Jobs by status view: every job grouped as open, in progress, or complete, in that workflow order, each group with its job count and share of all jobs, how many of its packs are signed, and how many reservations are still open in it, read from the status already on each job, so where the book stands is a number on the page, not a scan down the job list; a job carrying no status, or one the record does not recognise, reads as open, never silently dropped
- Read **packs by sign-off** at a glance: every job split by accepted, accepted with reservations, not accepted, signed with no result recorded, and not signed yet, with the reservations still open counted beside the ones cleared, so the jobs still waiting on a signature or a fix stay visible
- Read **completeness at a glance** on every job: checklist done count and percentage, photos on record, notes count, and signed or not, so a pack that is missing its proof is visible before it leaves
- **Print one clean pack** per job from the browser: business name and contact, client, job, date and place, the checklist with its dates, the photo references with their notes, the dated notes, the reservations with their clear-by and cleared dates, and the sign-off line with its result, all in the language chosen on the job record
- Save the **business profile** once, name and contact, and have it head every pack
- Export or import a **JSON backup** of everything: the business profile and every job with its checklist, photo references, notes, reservations, and sign-off

## Who we built it for

Trades, installers, repair and maintenance crews, cleaners, landscapers, and small service teams who need to show what was done on a job and get the client to sign for it, especially teams who work with clients in more than one language and are tired of proof scattered across camera rolls, text threads, and memory.

## Languages, properly

The interface carries the full OVIA language set: a **76-language picker**, English as the source, the French and Spanish interface wording written by hand, and the other 73 languages running through the same translate flow as the OVIA site. Each job also carries its **own pack language**: a client who receives French documents gets a French pack, even if the team works in English day to day. The interface and the pack wording in each of those three languages are written in that language, not passed through word-for-word machine translation.

## How the moat works

- **Your records accumulate here.** Every job closed with a signed pack makes the next dispute, warranty question, or repeat visit easier to answer. That growing, structured history is a switching cost no camera roll can match.
- **Language depth is the niche.** Global tools often add languages as a thin translation layer. We wrote the full workflow and the printed pack in English, French, and Spanish from the start, and the interface carries 76 languages.
- **The sign-off lives on the record.** A signature line gathered at the end of the job, on the same record as the checklist and the notes, ties the proof to the agreement. Separate apps never make that link.
- **Due dates are read back, not remembered.** The open reservations are grouped by the clear-by date written on each one, so what is already overdue and what falls due this week is visible at a glance, in the same three languages, before a client has to ask.
- **Clients are read back, not remembered.** The jobs are grouped by the client written on each one, with their signed packs and open reservations beside the count, so who is still waiting, and on what, is visible at a glance, in the same three languages, before the next job for that client starts.
- **Status is read back, not scanned for.** The jobs are grouped by the status written on each one, in the order the work moves through it, with their signed packs and open reservations beside the count, so how much is still open, how much is under way, and how much is complete is visible at a glance, in the same three languages, before the next job is booked.
- **A reservation carries its dates.** Each reservation sits on the job with the date it is to be cleared by and the date it was cleared, so a pack accepted with reservations states exactly what is still owed and by when, instead of leaving it to a later argument.
- **Completeness is visible before printing.** A pack that shows its own gaps, an unchecked item, a missing sign-off, gets finished on site instead of being argued about later.
- **It embeds in the end-of-job workflow.** Opening the record, checking the list, and signing the pack are not one-off tasks; they are the rhythm of finishing work. A tool that sits in that rhythm stays.
- **Clients see it.** Every pack a client signs came from here, counterparties discover the tool through the documents themselves.

## Local-first and private

There is no account and no server. Everything is stored only in the browser's local storage on the device where it is used. Nothing is sent anywhere. Export a backup regularly, and import it on another device whenever needed.

Photo references are file names and notes only. The photos themselves never enter the tool, never leave the device, and are never uploaded anywhere: they stay on the user's own device or storage, and the pack simply names them so the right picture can be found in seconds.

## Use it

Open the tool, add the business name and contact once, open the first job record, work the checklist while the work happens, and print the pack for the client to sign. No sign-up step stands in the way.

## The managed version: Prove It on Paper

Proof Pack is the free front door of **Prove It on Paper**, the OVIA system for job evidence run as a managed service. The tool shows the rhythm by hand: record, check, reference, note, sign. Prove It on Paper is the upgrade that runs that same rhythm for the business, records opened as jobs are booked, checklists and photo references gathered while the work happens, and a signed pack filed for every job, ready whenever a client, an insurer, or a dispute asks what was done and when. The free tool stays complete and local either way; the managed system is simply there when the volume of jobs outgrows the time for building packs by hand.

## Licence

MIT, see `LICENSE`.
