# Software Engineering Resume Building

A concise guide and open-source template list for preparing an ATS-safe, high-signal Software Engineering resume.

## 1. Core Principles for SWE Resumes

- **Keep it to 1 page** (unless you have 10+ years of experience or are writing an academic CV).
- **Use a single-column layout**: Multi-column sidebars, floating text boxes, skill progress bars, and icon fonts often scramble reading order when parsed by Applicant Tracking Systems (Workday, Taleo, iCIMS, Greenhouse).
- **Lead with impact, not duties**: Follow `Action Verb + Specific System/Scope + Quantifiable Result` (only include metrics you can defend in an interview).
  - *Weak*: `Worked on backend APIs and improved performance.`
  - *Strong*: `Consolidated 6 redundant PostgreSQL indexes and replaced offset pagination with keyset cursors, cutting peak DB CPU by 42% on the core orders endpoint.`
- **Put contact info in the document body, not headers/footers**: Some ATS parsers ignore Word headers and footers.

## 2. The 60-Second ATS Copy-Paste Test

Before submitting any exported PDF:
1. Open the PDF, press `Ctrl+A` / `Cmd+A` and copy all text.
2. Paste it into a plain-text editor (Notepad / TextEdit / VS Code).
3. Check that:
   - Your name, email, and links appear cleanly at the top.
   - Dates stay attached to the right company/role.
   - Bullet points read top-to-bottom without columns interleaving or garbled icon characters.

## 3. Recommended Open-Source Templates (Free, No Paywall)

- **LaTeX**:
  - [Jake's Resume (`sb2nov/resume`)](https://github.com/sb2nov/resume) — Classic single-column `pdflatex` SWE template.
  - [Awesome-CV (`posquit0/Awesome-CV`)](https://github.com/posquit0/Awesome-CV) — Modular XeLaTeX template popular for research and engineering roles.
- **Word (`.docx`), Markdown & Plain Text (No LaTeX required)**:
  - [ats-resume-templates (`poetsc/ats-resume-templates`)](https://github.com/poetsc/ats-resume-templates) — MIT-licensed collection of single-column `.docx`, Markdown, and plain-text templates (New Grad SWE, Backend SWE, Internship, Academic CV) plus a 60-second ATS audit checklist and before/after bullet rewrites.
- **JSON / Web**:
  - [JSON Resume](https://jsonresume.org/) — Open-source JSON schema and community themes for developer resumes.
