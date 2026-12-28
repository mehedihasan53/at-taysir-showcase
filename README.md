# At-Taysir Hifz Madrasa | School management system

[Mehedi Hasan Emon](https://github.com/mehedihasan53) · [Portfolio](https://mehedi-hasan-emon.vercel.app/) · [Case study](https://mehedi-hasan-emon.vercel.app/projects/at-taysir)

At-Taysir Hifz Madrasa needs to keep classroom records and assessment results together. A student can attend an ordinary class and also follow the Hifz curriculum. The design keeps a single student record across those activities.

![At-Taysir Hifz Madrasa — Bangla school homepage and admissions information](https://raw.githubusercontent.com/mehedihasan53/portfolio_mehedi/4e9e7d5b0190d64f1a210e15dc622262a6eb29d5/public/images/projects/at-taysir-home.jpg)

## What to look for

The image shows the public homepage. Staff work with separate screens for class records and marks. A student taking part in Hifz should appear on the relevant class list without needing a second enrollment.

## Academic workflow

| Role | Task | Output |
| --- | --- | --- |
| Administrator | Organize student records and classes | Class lists |
| Teacher | Enter marks for the selected class | Subject marks |
| Academic staff | Review assessments | Result sheets |

## Architecture

The Next.js interface supports Bangla and English. Firebase Authentication identifies staff, and the server checks permissions before accessing records in Supabase.

## Development status

This is a development case study. Accounts, canteen dues and Hifz progress tracking belong to the broader roadmap. The project is not presented as a verified production deployment.

---

**Repository scope** · Public project overview. The application source code and operational data are private.
