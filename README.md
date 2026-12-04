# Client Questionnaire — Schumacher Lane, PLLC

A single self-contained HTML file. No server, no database, no dependencies.
Everything a client types stays in their own browser until they choose to
save a file.

---

## ⚠️ Read this first

**This repository is public.** GitHub Pages does not publish sites from
private repositories on the GitHub Free plan (that requires GitHub Pro or
higher). That is fine — the *form* is meant to be public — but it means:

> **Never commit a client's saved answers to this repository.**

A saved questionnaire file contains Social Security numbers, dates of birth,
account numbers and a full financial picture. Git keeps everything forever;
deleting a file in a later commit does not remove it from history. The
`.gitignore` in this repo blocks the obvious filenames as a safety net, but
the real safeguard is the habit: **client answers go in the matter file, not
in git.**

What this repo versions is the **form** — the questions, wording, and layout.
Not the responses.

---

## Publishing

1. Push this repo to GitHub.
2. **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`.**
3. Wait about a minute. The site appears at
   `https://<your-username>.github.io/<repo-name>/`.

HTTPS is automatic and required — leave **Enforce HTTPS** checked. This
matters: over plain HTTP the page could be modified in transit, and an
injected script would see everything the client types.

### Custom domain

The form is served at **https://questionnaire.schumacherlane.com/**.

This is set up already. For the record, or if it ever has to be rebuilt,
the order matters — DNS record first, GitHub second, or the site goes dark
in between:

1. At the DNS provider (HostGator cPanel → Zone Editor), add a `CNAME`
   record: `questionnaire.schumacherlane.com.` → `derek94austin.github.io.`
2. Once that resolves, **Settings → Pages → Custom domain**, enter
   `questionnaire.schumacherlane.com`, Save. GitHub writes the `CNAME`
   file in this repo itself — do not hand-edit it.
3. GitHub issues the certificate automatically, usually within minutes.
   Then tick **Enforce HTTPS**.

This leaves the main schumacherlane.com site completely untouched.

---

## How the form is used

**Client side.** They open the link and work through the sections. **Progress is
kept in this browser automatically** — the *Keep my progress in this browser*
box in the status bar starts ticked, and answers are written to `localStorage`
about half a second after each keystroke. Closing the tab and reopening the link
on the same device shows a banner offering *Pick up where I left off* or *Start
fresh*; nothing is written while that banner is up, so an un-chosen draft is
never overwritten by stray typing.

Because this is on by default, page 1 carries a warning to press **Clear from
this browser** when finishing on a shared or public machine, and that button
sits in the status bar throughout. Unticking the box also erases the stored copy
immediately. Storage is per-browser and per-device: it does not follow a client
to their phone, and a private window gets no toggle at all (the form still
works, it just cannot remember).

**Save my answers** downloads a `.json` file. **Download PDF** opens the print
window for a copy to keep.

**Office side.** Open the same page (or the OFFICE build, which additionally
has attorney-only fields), press **Open saved file**, choose the client's
`.json`, and every answer is editable. Save again to produce a corrected
version.

**Keeping a history of a client's answers.** Each save is named
`Questionnaire-<Name>-<YYYY-MM-DD>.json`. Keeping successive saves in the
matter folder gives you a dated trail of what the client said and when,
without any infrastructure. The most recent file is the current one.

---

## What the form does for you

**Completeness check.** On the review page, every question that applies and is
still blank is listed, grouped by section, each one a button that jumps
straight to it. Alongside it are consistency warnings — answers that are each
fine on their own but do not add up (a vehicle marked financed with no
creditor named, a joint filing with an empty spouse page, no creditors at
all). "Do not leave blanks" is the instruction on page 1 of the paper packet;
this is that instruction, enforced.

**Saving and printing.** **Save my answers** downloads a single `.json` file
immediately — no password step. The file is plain text: it holds Social Security
numbers, dates of birth and account numbers, so it is ordinary client data and
belongs in the matter file, not in email any longer than it has to be.

Files saved by an earlier version of this form carry a `.slq` extension and are
encrypted. **Open saved file** still unlocks those with the password that was set
at the time — the form can read them, it just no longer creates them.

**Download PDF** in the header jumps to the review page and opens the print
dialog; choosing *Save as PDF* as the destination gives the client a copy for
their records. The printed version is the answers only — the completeness check
and the copy buttons are screen tools and are suppressed in print.

**Getting it to the office.** The form no longer sends anything anywhere. The
review page ends with a **Download PDF** button, and the same button sits in the
header on every page. There is no share sheet, no pre-addressed email, no
`mailto:` link and no network call of any kind — the page is inert. How the
client returns the PDF is between them and the office.

**Save my answers** still downloads a `.json` file, and **Open saved file**
still reads one back. That pair is what lets the office reopen a client's
answers and edit them; a PDF cannot be loaded back in.

The form also shows **no phone number, email address or any other way to reach
the office**. The firm name is the only thing left, as the letterhead on screen
and at the top of the printout; the `FIRM` block near the top of the file holds
nothing else. Clients get the contact details from wherever they got the link.

**Office view.** A toggle on the review page switches from the client's
read-through to the same answers regrouped in the order the schedules ask for
them — identity, Schedule A/B, D, E, F, G, I, J, Form 122, then the Statement
of Financial Affairs. Every value has a copy button, each section has a
"copy section" button, and a checkbox reveals what the client left empty.
It does not eliminate re-keying into Jubilee, but it makes it a great deal
faster and harder to get wrong.

---

## Statement of Financial Affairs

The SOFA section follows **Official Form 107**, Parts 1 through 12, questions 1
to 28, in the official order and wording, so answers transfer to the filed form
line for line. It is split across four pages of the questionnaire:

| Page | Covers | Questions |
|---|---|---|
| Income & Past Addresses | Parts 1–2 | 1–5 |
| Payments & Lawsuits | Parts 3–4 | 6–12 |
| Gifts & Transfers | Parts 5–7 | 13–19 |
| Accounts & Business | Parts 8–12 | 20–28 |

Each question is a No / Yes pair; answering **Yes** opens the detail table
underneath it, exactly as the official form does. Part 12 shows the perjury
warning and asks the non-attorney-preparer question; the client signs the real
Form 107 at the office.

**Dollar amounts.** Question 6 carries the §547(c)(9) threshold, **$8,575** for
cases filed on or after 01 April 2025. It is adjusted every three years — the
next adjustment is due 01 April 2028. Search `8,575` in `index.html`; it appears
in the question text and in the hint beneath it.

An earlier version of this questionnaire used the superseded Form 7 numbering
(questions 1–17). Files saved against that version still open: `migrateData()`
carries the sixteen answers that map one-to-one onto Form 107 and leaves the
rest in the file untouched, so nothing is lost even where a person has to
re-key it.

---

## Editing the form

Every question is one line in a schema, not hand-written HTML. Open
`index.html` and search for the section you want — for example
`Household goods and furnishings` or `EXP_ROWS`. The field helpers read:

```js
T('fieldId', 'Label', width)          // text
M('fieldId', 'Label', width)          // money
YN('fieldId', 'Question?', width)     // Yes / No
RAD('fieldId','Question?',['A','B'])  // pick one
TA('fieldId', 'Label')                // long answer
```

`width` is out of 12 columns. Adding a question is adding a line; removing
one is deleting a line. Conditional visibility is `showIf`, and any field
referenced by a `showIf` is wired to re-render automatically.

After editing, commit and push — GitHub Pages redeploys on its own, and the
commit history gives you a record of what the questionnaire looked like on
any given date.

---

## Two builds

| File | Attorney fields | Browser autosave | Use |
|---|---|---|---|
| `index.html` (WEB) | removed at build time | opt-in | published to clients |
| OFFICE build | present, behind *Attorney mode* | none | internal, kept off the web |

The attorney block is not merely hidden in the web build — it is deleted from
the file, so it cannot be revealed from the browser console.
