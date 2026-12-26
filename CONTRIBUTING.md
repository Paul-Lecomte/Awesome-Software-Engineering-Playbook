# Contributing to Awesome-Software-Engineering-Playbook

Thank you for your interest in improving this knowledge base! Every verified,
well-described resource makes the repository more useful for students,
developers, and engineers worldwide.

## Table of Contents

- [How to Contribute](#how-to-contribute)
- [Resource Quality Requirements](#resource-quality-requirements)
- [Formatting Conventions](#formatting-conventions)
- [Link Verification Requirements](#link-verification-requirements)
- [Validation Script](#validation-script)
- [Pull Request Guidelines](#pull-request-guidelines)
- [License and Attribution](#license-and-attribution)

## How to Contribute

You can contribute by:

1. **Suggesting a new resource** — open an issue using the *Resource suggestion*
   template, or submit a pull request that adds it to the right section.
2. **Reporting a broken link** — open an issue using the *Broken link* template
   with the exact URL and what you observed.
3. **Improving documentation** — fix typos, clarify descriptions, reorganize
   sections, or improve navigation using the *Documentation improvement* template.
4. **Improving a roadmap** — propose milestone or ordering changes backed by
   reasoning.

Before opening a pull request for a non-trivial change, please open (or find)
an issue discussing it first.

## Resource Quality Requirements

A resource is accepted only if it meets **all** of the following:

- **Real and verifiable.** The resource must exist, be attributable to a known
  author, publisher, institution, or project, and be reachable at the URL you
  provide. Never fabricate or guess URLs.
- **Genuinely educational.** It should teach, document, or demonstrate something
  accurately. Avoid SEO-driven content farms, affiliate funnels, abandoned
  projects (unless historically significant), and low-quality tutorials.
- **Authoritative where possible.** Prefer official documentation, university
  courses, recognized technical books, standards specifications, and actively
  maintained open-source projects.
- **Free-first.** Free and openly accessible resources are preferred. Paid
  resources are welcome when they are exceptional and clearly marked as *Paid*
  or *Freemium*.
- **Stable URL.** Prefer canonical, long-lived URLs (official docs roots,
  GitHub repository roots, publisher pages) over deep links that rot quickly.
- **Non-duplicative.** Check whether the same resource already exists elsewhere
  in the repository before adding it. The same URL should generally appear
  once, in its single best-fit section.
- **Correctly described.** The description must say what the resource is and
  why it is worth studying. No marketing fluff, no invented ratings, and no
  claims you cannot support.

## Formatting Conventions

Every resource entry uses this exact format:

```markdown
- [Resource Name](URL) — Short informative description of what it is and why
  it is worth studying. *(Type · Difficulty · Cost)*
```

Where:

- **Type** is one of: Book, Course, Documentation, GitHub Repository, Tutorial,
  Article, Video Course, Interactive Tool, Paper, Practice Platform, Cheat
  Sheet, Specification, Style Guide, Framework, Case Study.
- **Difficulty** is one of: Beginner, Intermediate, Advanced. Omit it only when
  it is genuinely indeterminable.
- **Cost** is one of: Free, Paid, Freemium.

Additional rules:

- Use an em dash (`—`) to separate the link from the description.
- Group entries under bold resource-type labels (e.g. `**Books**`,
  `**Courses**`) inside the most specific `###` subsection.
- Use GitHub-compatible Markdown only: no badges, no raw HTML, no custom
  containers.
- Internal cross-references between category READMEs use relative paths from
  the linking file (e.g. from a sibling category directory, write
  `../05-system-design/README.md` without link syntax in this guidance text).
- Keep the `## Contents` anchor list of each README in sync when you add or
  rename sections.

## Link Verification Requirements

Before submitting:

1. Open every URL you add or modify and confirm it resolves to the intended
   resource.
2. Run the validation script (below), including the `--network` check, and fix
   anything it reports for your changes.
3. If a URL is behind bot protection and you cannot verify it manually, say so
   in the pull request description rather than assuming it works.

Pull requests that introduce broken or unverifiable links will be asked to fix
them before merge.

## Validation Script

A lightweight, dependency-free Python script validates repository structure:

```bash
# Offline structural checks (missing READMEs, broken internal links,
# duplicate URLs, entry format, empty sections)
python -I scripts/validate.py

# Full check including external URL availability
python -I scripts/validate.py --network
```

The script uses only the Python standard library and exits non-zero when it
finds errors. Please run it before every pull request.

## Pull Request Guidelines

- Keep pull requests focused: one category or one concern per pull request
  where practical.
- Follow the existing tone and structure of the file you are editing.
- Reference the issue your pull request addresses (e.g. `Closes #12`).
- Include a short summary of what you verified (links checked, sections
  reorganized, validator output).
- Do not remove resources without a replacement rationale in the pull request
  description (dead link, duplicate, quality decline, licensing issue).
- Large reorganizations should be proposed in an issue first.

## License and Attribution

By contributing, you agree that your contributions are licensed under the
[MIT License](LICENSE) that covers this repository.

This repository links to third-party materials. Linking does **not** imply
ownership, endorsement, or licensing of any linked resource by this project.
All trademarks, titles, and content remain the property of their respective
authors and publishers. Never submit copyrighted material (book chapters, paid
course content, pirated PDFs) — only links and original descriptions.

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).