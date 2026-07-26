# Resume Tailoring Skill

**The resume that rebuilds itself from what you actually did - not a paraphrase of your old one.**

Every "resume customizer" (Simplify, Teal, Jobright, Rezi, Jobscan, ...) starts
from a thin **base resume** and *paraphrases* it to match a job description's
keywords. Your tailoring is capped by a lossy, pre-filtered input.

**Resume Tailoring Skill inverts that.** You keep a rich **work-context folder** of everything you have
actually done - every project, metric, and outcome across every vertical. For a
given JD, Resume Tailoring Skill:

- **Selects** the most relevant projects, roles, and bullets for *this* role,
- **Omits** what does not serve it (it will drop or swap whole projects, not just reword),
- **Rewrites** the survivors in impact-first **XYZ** form,
- **Scores** the result against a **21-factor ATS checklist** with a keyword-placement map,
- and outputs a reviewable **`changes.md` plan** plus the final tailored resume.

*Deep work context in -> JD-specific artifacts out.* Not paraphrase in -> paraphrase out.

---

## What's in this repo
```
resume_tailoring_skill/                     plugin + repo root
├── .claude-plugin/
│   └── plugin.json                     Claude Code plugin manifest
├── README.md
├── applications/                       starter - your per-company folders land here
└── skills/
    └── resumetailoringskill/           the skill itself
        ├── SKILL.md                       the orchestrator Claude follows (2-step method + rules)
        ├── references/
        │   ├── ats-checklist.md            the 21 ATS factors Resume Tailoring Skill scores against
        │   └── resume-format.md            the layout/section contract (de-personalized)
        ├── templates/
        │   ├── work-context-template.md    empty boast-doc skeleton (fill this with YOUR work)
        │   ├── work-context.example.md     fully worked FICTIONAL sample (delete before using)
        │   └── jd-template.md              empty JD skeleton
        └── examples/                       (optional worked sample folder)
```

## Install (Claude Code)
Pick one:

1. **As a plugin** (recommended - Claude auto-discovers the skill under `skills/`):
   add this repo through Claude Code's plugin flow (point it at your fork/repo).
   Update `homepage`/`repository` in `.claude-plugin/plugin.json` to your repo URL first.

2. **Copy just the skill** into your skills folder (all projects):
   ```bash
   git clone https://github.com/furkhan-ali-mo/resume_tailoring_skill.git
   cp -r resume_tailoring_skill/skills/resumetailoringskill ~/.claude/skills/resumetailoringskill
   ```
   Or drop it in a single project at `<project>/.claude/skills/resumetailoringskill`.

3. **Reference it in place** - keep the repo anywhere and point Claude at
   `skills/resumetailoringskill/SKILL.md` when you want to run it.

## Set up your project
```
my-job-search/
├── .claude/skills/resumetailoringskill/     ← this skill
├── work-context/
│   ├── boast-doc.md                ← from templates/work-context-template.md
│   └── projects/
│       ├── go-to-market.md
│       ├── product-strategy.md
│       ├── research.md
│       └── side-and-school.md
└── applications/                   ← one folder per company/role (auto-created)
    └── <Company> - <Role>/
        ├── jd.md                   ← Resume Tailoring Skill writes this from your pasted JD
        ├── changes.md              ← Resume Tailoring Skill writes this (you review it)
        └── resume/                 ← tailored resume output
```

## Use it
1. Fill `work-context/` with your real work (honest metrics only).
2. Set **`BASE_RESUME`**: point to a Google Doc / file that carries your
   formatting (Path A - copy-and-edit), or set it to `none` to build from
   scratch (Path B - uses `references/resume-format.md`).
3. **Give Claude the posting** - paste the JD text, a link, or even a screenshot -
   and say: **"run Resume Tailoring Skill for this JD."** You do **not** create files by hand.
   - **Step 0.5** creates `applications/<Company> - <Role>/` with `jd.md` + `resume/`.
   - **Step 1** writes `changes.md` (the tailoring plan).
   - **Review gate:** it **stops** for you to review selection, reasoning, and the
     21 ATS factors.
   - **Step 2**, only after your approval, produces the final one-page resume.

## Principles
- **Grounded in truth** - never fabricates a metric, tool, employer, or degree.
- **Selection over paraphrase** - picks and omits, then rewrites in XYZ.
- **ATS-aware** - 21 factors, keyword-placement map, knockout flags (location,
  work authorization) surfaced explicitly.
- **One page. No em-dashes.**

MIT licensed. Use it, change it, ship it.
