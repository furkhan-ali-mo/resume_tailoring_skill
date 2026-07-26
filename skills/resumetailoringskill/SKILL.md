---
name: resumetailoringskill
description: >-
  Rebuild a resume from a rich personal work context for a specific job description,
  instead of paraphrasing a base resume. Use when the user wants to tailor,
  customize, or generate a resume/CV for a target role and has (or will build)
  a record of their real work under `work-context/`. Selects the most relevant
  projects and bullets, omits the irrelevant, rewrites in XYZ impact form,
  covers a 21-factor ATS checklist, and outputs a `changes.md` plan plus the
  final resume. Triggers: "tailor my resume", "customize resume for this JD",
  "Resume Tailoring Skill", "run resumetailoringskill".
---

# Resume Tailoring Skill

**What makes this different from every "resume customizer":** they start from a
thin base resume and *paraphrase* it to match JD keywords. Resume Tailoring Skill starts
from a **rich work-context folder of everything the user has actually done** and **selects**
the most relevant projects, bullets, and outcomes for the target JD, **omits**
what is irrelevant, and **rewrites** the survivors in impact-first XYZ form. It
is *work context in -> JD-specific artifacts out*, not paraphrase in -> paraphrase out.

This is a **human-in-the-loop** workflow. Run it in order and do not skip the
review gate:

- **Step 0** - gather inputs and set config.
- **Step 0.5** - scaffold the application folder from a pasted JD (or screenshot).
- **Step 1** - author `changes.md` (the tailoring plan).
- **REVIEW GATE (STOP)** - present `changes.md` and wait for the user's approval.
  Do **not** start Step 2 on your own.
- **Step 2** - implement the approved plan into the resume document.

---

## Step 0 - Config & inputs (read before doing anything)

Gather these from the user's project:

- **Work context:** `work-context/boast-doc.md` plus `work-context/projects/*.md`
  (one file per vertical, e.g. `go-to-market.md`, `product-strategy.md`,
  `research.md`, `side-and-school.md`). This is the source of truth for every
  experience, project, metric, and outcome. **Never invent facts not in the
  work context** - if something is missing, ask.
  - **Read ONLY the user's real work context** (`work-context/boast-doc.md` and
    `work-context/projects/*.md`). **Ignore any file named `*.example.md`, and never
    read the skill's own `templates/` or `examples/` folders as work-context data** -
    those are fictional samples. If the only work-context content you can find is a
    Resume Tailoring Skill example/sample, stop and ask the user to add their real work context.
- **Target JD:** `applications/<company-role>/jd.md` - the job description +
  any fit notes.
- **ATS checklist:** `references/ats-checklist.md` (the 21 factors). Apply it
  explicitly, one factor at a time.
- **Resume format spec:** `references/resume-format.md` (layout/section
  contract every resume must conform to).

### `BASE_RESUME` config (set this once)

The user tells you where their base resume lives. Set:

```
BASE_RESUME = <one of>
  - a Google Doc / file that already carries the user's formatting   -> use Path A
  - "none"                                                            -> use Path B
```

**Branch on it in Step 2:**
- **Path A - Copy-and-edit** (BASE_RESUME is a real doc): copy that doc, then
  change only TEXT. Formatting comes from their copy for free; do not rebuild it.
- **Path B - Build-new** (BASE_RESUME = none): build the resume from scratch,
  laying it out per `references/resume-format.md`.

Never edit the user's original base or any existing tailored doc - always work
on a copy (Path A) or a new document (Path B).

---

## Step 0.5 - Scaffold the application folder (from a pasted JD or screenshot)

When the user gives you a new job posting - as pasted text, a link, or a
screenshot/image - **create the per-company folder and `jd.md` before anything
else.** Do not require the user to make files by hand.

1. Read the posting (extract the text from a screenshot/image if that is what you
   were given).
2. Derive a short folder name: `<Company> - <Role>` (e.g. `Acme - Product Manager Intern`).
3. Create `applications/<Company> - <Role>/` with:
   - `jd.md` - fill it from `templates/jd-template.md`: company one-liner, role,
     **location / work-model**, term/start, **work-auth/sponsorship** line,
     responsibilities, requirements, nice-to-haves, and a raw **fit-flags** block
     (factors 20 location, 21 sponsorship, 8 title-vs-background, and the angle).
   - an empty `resume/` subfolder (for the tailored output).
4. Confirm the folder path back to the user, then proceed to Step 1 for that role.

If `applications/` does not exist yet, create it. One folder per company/role;
never mix two postings in one folder.

---

# STEP 1 - Author `changes.md` (the tailoring plan)

Read the whole work context, the JD, and `references/ats-checklist.md`. Then write
`applications/<company-role>/changes.md` containing all of the following.

## 1. Central bet + fit
State, in one or two lines, the single winning narrative for this role (what the
company most wants, mapped to the user's strongest real evidence). Give an honest
fit estimate and list **flags/knockouts** explicitly (see ATS factors 20 location
/ work-model and 21 work authorization / sponsorship - always call these out).

## 2. What the company cares about (ranked)
Rank the role's top needs from the JD, and next to each, name the specific work context
evidence (project + bullet) that answers it. This is the **selection** decision:
which projects/experiences come in, and which get cut.

## 3. Section-by-section (before -> after)
For every section (Summary, Work Experience, Education, Projects, Skills), give
the concrete edits: which projects/bullets to keep, rewrite, add, reorder, or
**remove**. You may swap an entire project for a more relevant one, drop bullets
that do not serve this JD, and re-title roles. Write each final bullet out in
full, already in XYZ form (see the bullet contract below) - do not just describe
the change.

## 4. ATS checklist coverage (MANDATORY - all 21 factors)
Walk `references/ats-checklist.md` **one factor at a time**. Do not apply it
silently. Include a **keyword placement table** (JD keyword -> exactly where it
appears in the resume). Call out factor 20 (location/work-model) and factor 21
(work authorization/sponsorship) as explicit knockout flags. The Step 1 output is
incomplete without this section.

## 5. XYZ read-back
List every Work Experience and Projects bullet and confirm each (a) opens with an
outcome, not a doing-verb, and (b) carries an impact (quantified where a real
number exists, else qualitative). Paraphrase any that fail, then finalize.

---

## The bullet contract (applies to EVERY bullet, always)

Every Work Experience and Projects bullet - newly written, edited, or carried
over - MUST lead with the result in XYZ form.

**XYZ formula:** `Accomplished [X] as measured by [Y] by doing [Z].`
- **X** = the real business/user impact (lead with this).
- **Y** = the metric (%, $, users, time saved). A technical number (accuracy,
  latency) is usually **Y**, not X; the business outcome it produced is X.
- **Z** = the specific action/skill/tool.

Open with X. **Never open with a doing-verb** (Managed / Worked on / Responsible
for / Ran / Owned / Built / Led / Helped / Contributed / Diagnosed ...). Lead with
a quantified impact where a real number exists; otherwise lead with a qualitative
impact - **never invent a number.**

**Specificity:** name what the thing actually was, what was wrong or done, and how
it was fixed, so a cold reader cannot misread it. Never write "a feature" or "a
metric" when the real noun exists in the work context.

**No em-dashes.** Use a spaced hyphen ` - ` everywhere. Em-dashes read as
AI-generated.

---

# REVIEW GATE - STOP and wait for the user

**Step 1 is done. Do NOT start Step 2 automatically.** Present `changes.md` and
explicitly hand it to the user to review:

- the **selection** (which experiences/projects/bullets were pulled in vs cut, and why),
- the **reasoning** against the JD and the company's stated needs,
- the **ATS 21-factor** coverage and keyword-placement table,
- the **flags** (location, work authorization, title framing).

Wait for the user to approve or request changes. Revise `changes.md` and
re-present as many times as needed. **Only proceed to Step 2 after the user
explicitly approves.** If unsure whether you have approval, ask - do not assume it.

---

# STEP 2 - Implement `changes.md` into the resume

After the user approves `changes.md`, implement it per the `BASE_RESUME` branch.

### Path A - Copy-and-edit (user has a base resume doc)
1. Copy the base doc into the application's folder, named
   `<Name>_<Company>_<Role>_Resume`. Work only on the copy.
2. Apply `changes.md` as **TEXT edits only** - prefer index-free find-and-replace
   for wording swaps; inspect the doc only for structural changes (add/delete/
   reorder a bullet or project). The copy supplies FORMATTING; it never licenses
   keeping the base's wording - every bullet's text must still become what
   `changes.md` specifies, in XYZ form.
3. Do not touch formatting, sections, fonts, margins, or spacing.

### Path B - Build-new (no base resume)
Build the resume from scratch, following `references/resume-format.md` exactly
(section set + order, one page, single column, ATS-friendly, contact line,
right-tab dates, spaced hyphens).

### Hard rules (breaking any voids the output)
1. **Never use em-dashes.** Spaced hyphen ` - ` only.
2. **Work on a copy or a new doc - never edit the user's original.**
3. **Standard sections, standard order:** Summary, Work Experience, Education,
   Projects, Skills & Certifications. (Adapt names only if the user's format
   demands it.)
4. **Every bullet obeys the bullet contract above** (lead with X, no banned
   openers, real numbers only).
5. **One page.** Verify by exporting a PDF and checking before declaring done.
6. **Never fabricate** a metric, tool, employer, degree, or affiliation not in
   the work context.

**Final verification (before declaring done):** read back every Work Experience
and Projects bullet; confirm each opens with an outcome and carries an impact;
scan for banned openers and em-dashes; confirm one page. Fix any failure, then
report.
