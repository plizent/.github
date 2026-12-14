# Accessibility

<!--
Include a brief statement describing why accessibility matters to your
project, who should be able to use and contribute to it, and what this
document covers, such as your accessibility commitments, contributor
expectations, and issue-reporting process.

Write for people who may read this after encountering a barrier. Use plain
language and describe user experiences rather than relying on legal
language, technical jargon, or standards codes.
-->

Plizent Foundation is an open-source, non-profit research organization for 
reliable AI, cloud, and distributed systems, from academic research to 
implementation. Everyone should be able to rely on our systems, and 
everyone should be able to easily understand and reproduce quality 
research. We want everyone — including people with disabilities and 
people using assistive technology — to be able to read, navigate, and 
contribute to this site.

This document explains our accessibility commitment, how contributors can 
help us uphold it, and how to report accessibility issues.

If you hit a barrier in our papers, docs, tools, or contribution process, 
tell us. We will help.

> [!NOTE]
> This is the organization-wide statement. A repository may add its own 
`ACCESSIBILITY.md` with project-specific details, and that file takes 
precedence for that project.

## Priorities

<!--
Describe the outcomes the project prioritizes and how it works toward them.
If you name a WCAG level as an accessibility target, make clear that it is
an aspirational goal rather than a verified conformance claim. Only claim
conformance after an evaluation, and identify the evaluated scope, date,
method, and evaluator. Also describe the areas you prioritize, such as
keyboard, screen reader, content, or language support.
-->

Our goal is that anyone can read our research, run our tools, and contribute, 
without needing a workaround. We focus on:
 
- **Research outputs:** papers, reports, and preprints available in an 
accessible format (tagged PDF or HTML), As we use LaTeX, mathematical 
equations should have meaningful text representations where possible. 
Figures, charts, and tables should include descriptive captions and text 
alternatives.
- **Architecture and data visualizations** every diagram, benchmark chart, 
and dashboard should provide text equivalent (description or data table) or 
data equivalents and never rely on color alone.
- **Tools and CLIs:** Support keyboard navigation where applicable, provide 
clear error messages, and ensure output remains understandable without 
color, symbols, or animation.
- **Documentation and notebooks:** Use logical headings, descriptive links, 
alt text, labeled code blocks, and simple language with specified terms.
- **Demos and outputs:** Essential information must not be available 
exclusively through images or audio. Provide appropriate captions, 
transcripts, and text alternatives for multimedia content.
 
<!-- 
Our goal is WCAG 2.2 Level AA for web content and interfaces. This is a 
goal, not a claim. We have not had a formal evaluation, so we do not claim 
conformance.
-->

## Contributor expectations

<!--
Describe the accessibility guardrails that apply to contributions,
including relevant testing, documentation, and continuous integration
checks. Name specific tools only when the project uses them, and explain
what evidence contributors should include with user-facing changes.
-->

| If you contribute... | Please check |
| --- | --- |
| Docs, READMEs, papers | Heading order, descriptive link text, alt text, plain language |
| Diagrams and charts | A text description or data table; prefer text-based diagrams (for example Mermaid) over screenshots |
| Dashboards and UIs | Keyboard use, visible focus, contrast, not color-only meaning |
| CLIs and logs | Readable without color; honor `NO_COLOR` where practical |
| Notebooks and demos | Headings, alt text for plots, captions or transcripts for media |

In your pull request, add one line on how you checked (for example, 
"keyboard walkthrough" or "tested with NVDA"). If you could not test, 
say so. That is fine.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution process.

## Reporting accessibility issues

<!--
Provide a direct, accessible way to report a barrier or request help.
Invite useful context such as the affected task, URL, observed behavior,
browser, operating system, and assistive technology. Make screenshots or
recordings optional and do not require disability disclosure.
-->

- **GitHub:** open an issue in the affected repo, or in 
[plizent/.github](https://github.com/plizent/.github/issues).
 
Helpful but optional: what you tried to do, the page, paper, or command, 
what happened, and your browser, OS, and assistive technology. Screenshots 
are optional.

You never need to share any disability information. If you need help writing 
up a report, tell us.
 
> [!NOTE]
> Reporting currently requires a GitHub account. See 
[Known Limitations](#known-limitations).

<!--### Severity-->

<!--
If your project uses severity levels, define them and give practical
examples based on how strongly a barrier affects a user's ability to
complete a task. Keep labels consistent with your issue template and
resolution targets if those processes exist. Maintainers can assign or
confirm severity during triage; reporters do not need to.
-->



### How we respond

<!--
Explain what reporters can expect after submitting an accessibility issue,
including acknowledgement, status updates, workarounds, expected timelines,
and opportunities to verify a fix. Use commitments your project can
consistently uphold.
-->


- We acknowledge your report within **7 days**.
- After reviewing it, we tell you whether we could reproduce the barrier and what we plan to do.
- We share an update whenever the status changes, and at least every **30 days** while your report is open.
- We offer a workaround or alternative format when we can.
- We give you an expected timeline when we can. This is an estimate, not a guarantee. If it changes, we will tell you why.
- We invite you to confirm the fix before we close the issue.

## Ownership and maintenance

<!--
Identify the team, role, or maintainer responsible for accessibility and
describe their responsibilities to the project. Include the review cadence
and how ownership transfers when responsibilities change.
-->


The Plizent maintainers are responsible for accessibility. They triage 
reports and keep this document accurate.
 
This document is reviewed at least every **6 months**. When responsibilities 
change, the outgoing maintainer hands over open reports, and this file is updated.
 
*Last reviewed: 12-15-2026*

## Supported environments

<!--
List the platforms, devices, browsers, input methods, and assistive
technologies the project supports or has tested. Include versions where
useful, note partial support, and avoid implying support for combinations
that have not been evaluated.
-->

 
We aim to support:
 
| Category | Aim to support |
|----------|----------------|
| Browsers | Current Firefox, Chrome, Safari, and Edge |
| Screen readers | NVDA, VoiceOver, and TalkBack |
| Input | Keyboard and touch |
| Display | Zoom to 200%, high contrast, dark mode, reduced motion |
| Terminals | Common Linux, macOS, and Windows terminals |

> [!IMPORTANT]
> We have **not yet formally tested** these environments. Support for 
combinations not listed here is unknown, not excluded. If your setup is 
different, please tell us how it goes.

## Known limitations

<!--
Describe known barriers in terms of the affected user experience, such as
"videos do not have captions," rather than standards codes. Include
available workarounds or equivalent access and link to tracked issues. If
no limitations are currently documented, describe what has been tested
instead of claiming that no barriers exist.
-->

We have not completed a formal evaluation, so we cannot say there are no barriers.
 
- **Reporting requires a GitHub account.** If GitHub itself is a barrier for you, we do not yet have another way to report. We plan to add one.
- **No formal testing yet.** We have not yet tested our projects with assistive technology.
 
Known barriers will be tracked as issues in the affected repository.

## Feedback and improvements

<!--
Explain how users and contributors can suggest improvements to this
statement or the project's accessibility practices. Direct active
accessibility barriers to the reporting process above.
-->

You can suggest changes to this document by opening a pull request or an 
issue in [plizent/.github](https://github.com/plizent/.github/issues). If a 
barrier is blocking you right now, use 
[Reporting Accessibility Issues](#reporting-accessibility-issues) so it is 
triaged and tracked.

## Need Help?
 
- Read the [README](README.md)
- Follow our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- See [CONTRIBUTING.md](CONTRIBUTING.md)
 
Thank you for helping make **Plizent** accessible to everyone!
