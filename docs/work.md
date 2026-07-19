---
layout: default
title: My Work
description: Understanding complex systems through data, documentation, and continuous learning.
last_updated: 2026-07-19
---

These selected projects span different technologies and responsibilities, but they all share the same goal:

**Understanding complex systems and improving them.**

---

## Production Data Operations

### System

Production reference data sits at the intersection of upstream vendors, internal processing, and downstream consumers. Even small changes can affect many records and multiple teams, so understanding the surrounding system is just as important as making the change itself.

### How I came to understand it

My understanding grew gradually through day-to-day operational work.

Each request required learning another part of the ecosystem: how data entered the platform, how different datasets related to one another,
which business rules governed them, and how downstream clients relied on the results.

Over time, individual requests stopped feeling like isolated tasks and started revealing the larger system behind them.

### Typical work

A typical production request usually involved:

* understanding the business context
* identifying affected records
* tracing relationships across datasets
* assessing downstream impact
* preparing and validating SQL updates
* documenting changes for future reference

Although the details varied from request to request, the overall process remained remarkably consistent.

### Representative examples

Examples of work included:

* maintaining production reference datasets containing millions of financial records
* performing validated SQL updates in production environments
* reviewing vendor notifications before applying changes
* participating in large-scale remediation efforts affecting thousands of records
* collaborating with engineering teams when operational work uncovered broader technical issues

### What I've learned

Production data work is rarely just about changing data.

The technical part is often straightforward. The difficult part is understanding how business rules, operational processes, and downstream
dependencies interact so that a change remains correct beyond the database itself.

---

## Technical Investigations

### System

Production issues rarely exist within a single database or application.

Investigations often span operational processes, SQL queries, transformation logic, source data, internal tooling, and communication between multiple teams.

### How I came to understand it

Early investigations focused on answering immediate operational questions.

As I gained experience, I became more comfortable following issues across system boundaries, reading unfamiliar code, consulting existing documentation, and identifying where assumptions between systems no longer aligned.

Each investigation became an opportunity to better understand how the platform functioned as a whole.

### Typical work

Typical investigations involved:

* reproducing reported issues
* analyzing affected records with SQL
* reviewing transformation logic
* tracing data lineage
* comparing expected and actual behaviour
* documenting findings
* discussing possible solutions with engineering teams

### Representative examples

Examples included:

* tracing data through Python, Perl, and C++ codebases
* identifying root causes of production data issues
* documenting technical findings in Jira
* assessing operational impact before changes were made
* translating technical investigations into language accessible to non-technical stakeholders

### What I've learned

The best investigations don't simply identify what went wrong.

They explain why the system behaved as it did, what assumptions broke down, and how similar issues can be prevented in the future.

---

## Documentation & Knowledge Management

### System

Operational knowledge naturally becomes distributed across people, tickets, emails, meetings, and personal experience.

Without deliberate effort, that knowledge becomes difficult to discover and even harder to maintain.

### How I came to understand it

Many documentation opportunities appeared while investigating unrelated work.

Whenever I encountered repeated questions, undocumented procedures, or knowledge known by only a few people, I saw an opportunity to make that knowledge easier to find and reuse.

### Typical work

Typical documentation work included:

* documenting operational procedures
* maintaining internal knowledge bases
* expanding onboarding material
* recording technical investigations
* organizing reference information
* improving documentation structure over time

### Representative examples

Examples included:

* creating documentation for financial asset classes
* expanding ESG knowledge resources
* documenting previously undocumented workflows
* improving onboarding material for new team members
* maintaining operational guidance alongside evolving processes

### What I've learned

Documentation is most valuable when it becomes part of everyday work rather than an afterthought.

The goal isn't simply to preserve information-it's to reduce uncertainty, shorten learning curves, and help people make better decisions.

---

## Building This Site

### System

GitHub Pages, Jekyll, Markdown, Git, and GitHub.

Although I had previously built websites using visual editors, I wanted more control over the site's structure, content, and customization. Rather than moving to another drag-and-drop platform, I chose GitHub Pages as an opportunity to learn a documentation-first workflow.

### How I came to understand it

I started with the default GitHub Pages theme and treated the project as an exercise in understanding an unfamiliar system rather than simply customizing a website.

Instead of following a single tutorial from beginning to end, I read the official documentation, explored the existing project structure, experimented with small changes, and observed how layouts, Markdown, Liquid templates, CSS, and Git worked together.

As my understanding grew, I became increasingly comfortable modifying existing components before eventually creating my own.

### Typical work

Building the site typically involved:

* reading documentation before making changes
* tracing how layouts, includes, and styles interacted
* making small, reversible experiments
* testing changes locally before publishing
* using Git branches to keep individual changes focused
* documenting decisions as the site's structure evolved

Over time, these activities became a repeatable workflow rather than a series of isolated experiments.

### Representative examples

Examples included:

* customizing layouts and navigation
* creating reusable page templates
* extending the default footer with page metadata
* restructuring the site's content around a consistent theme
* adopting a branch-based Git workflow with feature branches, pull requests, and incremental commits

### What I've learned

Learning an unfamiliar technology stack doesn't require understanding everything at once.

What helped most was developing a repeatable process: understand one part of the system, make a small change, verify the result, and build from there.

As the workflow became more consistent, my confidence grew alongside it.

I also found that I prefer working with Git from the command line rather than through a graphical interface. Terminal commands behave consistently across editors, IDEs, and operating systems, making the workflow easier to transfer between environments.

Although this project is maintained by a single person, I chose to use feature branches and pull requests as if I were collaborating with a team. The extra step encourages smaller, more focused changes and helps build habits that transfer naturally to collaborative software development.
