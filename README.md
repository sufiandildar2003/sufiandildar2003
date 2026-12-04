# Hamrah Pakistan – Travel Website (Case Study)

**Live site:** [hamrah-pakistan.vercel.app](https://hamrah-pakistan.vercel.app)
**Role:** Freelance Full Stack Developer (paid client project)
**Stack:** Next.js 16 · React 19 · TypeScript · Tailwind CSS · Zod · Vitest · built with Claude Code

> The source code belongs to the client and is private. This repo documents the project.
<img width="1352" height="639" alt="image" src="https://github.com/user-attachments/assets/e4165c5a-9587-4c88-9536-6c1079ba99ba" />
<img width="1354" height="642" alt="image" src="https://github.com/user-attachments/assets/f6dd78f5-0886-48a4-ae0a-65035ee67ee4" />
<img width="1351" height="640" alt="image" src="https://github.com/user-attachments/assets/fa96ea66-a3f3-4d3c-b0a4-91bfe0539e25" />


## The project

A 33-page prerendered website presenting a 15-day small-group journey through northern Pakistan, with destination guides and a photo gallery for international visitors.

## What I built

- **33 prerendered pages** for fast loading and good SEO.
- **Urdu Nastaliq text** with correct right-to-left handling alongside English.
- **A drag-to-explore photo gallery** with place filters, fully keyboard-accessible.
- **100+ automated tests (Vitest)** covering content rules, data integrity, navigation and SEO metadata.
- **Zod-validated JSON content**, so a bad content edit fails the build instead of breaking the live site.

## Why the tests matter

With 33 pages driven by content files, one small edit could silently break a page, a link or the SEO metadata. The test suite and schema validation catch those problems before deployment, so new pages and changes ship safely.

## How I worked

I used **Claude Code** for AI-assisted development and backed it with automated tests, so the speed of AI never came at the cost of quality.

## Tech stack

| Area | Tools |
|---|---|
| Framework | Next.js 16, React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Content validation | Zod |
| Testing | Vitest (100+ tests) |
| Hosting | Vercel |
