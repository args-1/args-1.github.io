# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS: a single `index.html` (plus local assets) with no build step, hosted on GitHub Pages (`*.github.io`).

## Users

- **Primary: recruiters and hiring managers** for **AI/agent engineer** and **backend engineer** roles. They scan for a quick read on role fit, stack and measurable impact, then make contact or download the résumé. Copy is written for them: plain language, outcomes before mechanisms, and acronyms expanded on first use.
- **Secondary: engineering peers** who want to judge technical depth, usually through Tachyon and the GitHub profile. The technical detail stays, beneath the plain-language lead.

The page does not state job-search availability (user decision).

## Product Purpose

This is the personal portfolio of Arghya Sahoo, a software engineer based in Kolkata. It turns a two-page résumé into a single page that shows how good the engineering is, not only that it happened. Success means a recruiter reaches out (by email or LinkedIn), or a peer opens Tachyon or the GitHub profile.

## Positioning

Arghya's range is unusual: it covers mechanical-sympathy systems work (a zero-allocation Java 21 order book with O(1) price-time priority and no GC overhead), agentic tooling built in production (a LangGraph command orchestrator and a multi-tenant JIRA automation system with CLI, Web and MCP interfaces), and compliance-critical enterprise finance workflows (swap trade termination on Oracle AQ). The impact is measured, not asserted.

## Operating Context

A visitor arrives from a résumé link, LinkedIn, GitHub or a recruiter pipeline. Desktop and mobile are both expected. Typical visits are short, and a quick scan comes before any deep read.

## Capabilities and Constraints

- One page only, deployable as-is to GitHub Pages.
- Contact channels shown: email `sahoo.arg@gmail.com`, LinkedIn `https://in.linkedin.com/in/arghya-sahoo`, GitHub `https://github.com/args-1`.
- **The phone number is not shown publicly** (user decision).
- Tachyon repo: `https://github.com/args-1/tachyon`.
- IEEE paper: `https://ieeexplore.ieee.org/abstract/document/10335061/`.
- Downloadable résumé: `assets/arghya-sahoo-resume.pdf` (a copy of the source résumé).
- Not provided: a headshot, a custom domain.

## Evidence on Hand

All facts come from the source résumé `TGVMUTB-120099.pdf`:
- Role: Associate Software Engineer, NRI FT India, Kolkata, Oct 2022 to present.
- Impact figures: 20 hrs/week of PM overhead removed; deployment time cut by 66% (from 6 h to 2 h per sprint); 5+ hrs/week of engineering bandwidth recovered.
- Project: Tachyon (Java 21; low-latency; bit manipulation; zero-allocation; intrusive free-list memory pool; hierarchical bitmap price registry).
- Education: B.Tech CSE, Techno International New Town, CGPA 9.22, July 2023.
- Publication: co-author of "Comparative Analysis of BERT Models for Sentiment Analysis on Twitter Data", IEEE, Aug 2023.
- Awards: Shining Star Award, NRI FT India, 2024 and 2026.
- Skills: Java 21, Python 3.12, Bash 4.4, SQL; Spring Boot 3, Apache CoreUtils, LangGraph; Docker, Kubernetes, Jenkins, Git, Gradle, Maven; Microservices, MVC, DDD, CI/CD, REST, DSA, prompt and context engineering.

Absences that must not be fabricated: testimonials, employer logos, benchmark latency numbers for Tachyon, GitHub star counts, and any metric not listed above. Illustrative visuals of the mechanisms are allowed, but they must not carry invented performance numbers.

## Product Principles

1. Every claim on the page traces back to the résumé; numbers are never inflated.
2. Show the mechanism, not just the label: depth should be visible to an engineer within seconds.
3. Recruiters get role, impact, stack, contact and the résumé within one scroll.
4. Static, fast and dependency-light, in keeping with the zero-overhead ethos of the work.

## Accessibility & Inclusion

Meet WCAG 2.2 AA: semantic landmarks, keyboard reachability, visible focus, sufficient contrast, and `prefers-reduced-motion` respected.
