# Project Documentation

## Purpose

This folder contains documentation that is too detailed for the main README. The main README gives the summary; this folder gives the evidence and detail.

## What to Place Here

| Location | Content |
|---|---|
| [`architecture/`](architecture/README.md) | Architecture diagrams and technical design documents |
| [`screenshots/`](screenshots/README.md) | Screenshots or photographs of the working project |
| [`demo/`](demo/README.md) | Demonstration video link and description |
| [`publications/`](publications/README.md) | Research papers and publication links |
| `docs/` itself | Requirements, project reports, user manuals, and presentations |

## Naming Conventions

- Use lowercase words separated by hyphens, for example `user-manual.md`.
- Do not use spaces or labels such as `final` and `latest` in file names.
- Prefer Markdown for text, because GitHub displays it and shows what changed. Use PDF for formally submitted reports.

## Examples of Acceptable Content

- `requirements.md`
- `user-manual.md`
- `project-report.pdf`
- `review-1-presentation.pdf`

## Keeping Documentation Up to Date

Update documentation as you work. Do not leave it until the final week.

| Project stage | Update these files |
|---|---|
| Planning | README overview and objectives, `TEAM.md` |
| Design | Architecture diagram, technology stack, design documents |
| Development | Installation steps, `.env.example`, `src/README.md`, `CHANGELOG.md` |
| Testing | Test cases, actual results, performance measurements |
| Completion | Screenshots, demo video, publications, references, project status |

## Submission Checklist

The team leader should confirm every item before submission.

**Content**

- [ ] The template notice and all Guidance notes are removed from the main README.
- [ ] All `[UPPERCASE_TEXT]` placeholders for project details are replaced. Placeholders inside the example commands in `CONTRIBUTING.md` may remain.
- [ ] Sections that do not apply are marked `Not Applicable`.
- [ ] The sample architecture diagram is replaced in both the main README and `docs/architecture/`.
- [ ] At least three actual screenshots are included, and `assets/screenshot-placeholder.svg` is deleted.
- [ ] The demo video opens in a private browser window.
- [ ] Publications are genuine, or marked `Not Applicable`.
- [ ] Team details match in the main README and `TEAM.md`.
- [ ] External code, datasets, and resources are credited.

**Quality**

- [ ] Someone outside the team installed and ran the project using only the README.
- [ ] Test results show what actually happened.
- [ ] All links work, and all images appear on GitHub.
- [ ] Technology-specific rules are added to `.gitignore`.

**Security**

- [ ] No passwords, API keys, or `.env` files are present in the files or commit history.
- [ ] Screenshots, videos, and datasets do not reveal private information.
