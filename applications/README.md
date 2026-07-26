# applications/

This is where **one folder per company/role** lives. Each gets its own `jd.md`
(the posting), a `changes.md` (Resume Tailoring Skill's tailoring plan), and a `resume/`
subfolder for the tailored output:

```
applications/
└── <Company> - <Role>/
    ├── jd.md          the job posting (+ fit flags)
    ├── changes.md     Resume Tailoring Skill writes this in Step 1 (you review it)
    └── resume/        the tailored resume output (Step 2)
```

## How to add a new application (you don't create files by hand)

Just give Claude the posting - **any** of these work:
- paste the **JD text**,
- paste a **link** to the posting, or
- drop a **screenshot / image** of the posting.

Then say: **"run Resume Tailoring Skill for this JD."**

Resume Tailoring Skill's **Step 0.5** will:
1. read the posting (including extracting text from a screenshot),
2. create `applications/<Company> - <Role>/` for it,
3. write `jd.md` (company, role, location/work-model, work-auth, responsibilities,
   requirements, nice-to-haves, and raw fit-flags), and
4. create an empty `resume/` subfolder.

From there it continues to **Step 1** (writes `changes.md`), **stops for your
review**, and only then runs **Step 2** to produce the resume.

> Prefer to do it manually? Copy `../skills/resumetailoringskill/templates/jd-template.md`
> into a new `applications/<Company> - <Role>/jd.md` and fill it in.

*(This folder ships empty on purpose - your real applications go here.)*
