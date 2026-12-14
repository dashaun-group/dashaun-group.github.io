# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS with a small inline script, no build step, hosted on GitHub Pages at https://dashaun.group (custom domain added 2026-12-14; first published at https://dashaun-group.github.io). Never served from dashaun.com.

## Users

- Conference attendees and customers watching a Spring Application Advisor upgrade demo, who open the site from a slide, a QR code, or a repo link, on a laptop or a phone.
- DaShaun Carter (Spring Developer Advocate), who presents the demo and uses the site as the public front door of the platform.

## Product Purpose

The public landing page for DaShaun Group Insurance, the fictional insurer whose platform lives in the dashaun-group GitHub org. It makes the demo platform feel like a real business with a real customer journey, and it connects visitors to the code, the live system, and dashaun.com. Success: a visitor understands in seconds what the platform is, can follow the story into the repositories, and, when the demo is running, can open the live gateway dashboard.

## Positioning

The insurer is fictional, but the platform behind it is real and running: eight Spring Boot microservices on Java 8, Spring Boot 2.7.0, and Spring Cloud 2021.0.3 that get upgraded live with Spring Application Advisor. The landing page is the only place where the business story and the engineering story meet.

## Operating Context

- Backend: Spring Cloud Gateway at https://api-gateway.dashaun.group behind Cloudflare. When it is up, `GET /actuator/health` returns `{"status":"UP"}` and `/` serves the live version dashboard.
- The backend is often down between demos. When it is down the page must be a complete, polished landing page with no sign of failure.
- Demos reset through the private demo-ops CLI; the baseline stays on `main` in each repo.

## Capabilities and Constraints

- "System Status" button appears only after a successful CORS health check of the gateway; it links to the gateway dashboard. Any failure, timeout, or missing CORS header keeps it hidden.
- No forms and no collection of personal data. Nothing on the page may work as a real insurance quote or payment flow.
- Sample data must match the services: customer C-1001 Dana Rivera, quote Q-2026-0117 (AUTO-PLUS, $184.50/month, PREFERRED, APPROVED), underwriting risk score 0.18 ACCEPT, policy PL-40012 active for 2026, payments $184.50 monthly on autopay, claim CL-90021 IN_REVIEW with a $2,140.00 estimate.

## Brand Commitments

- Name: DaShaun Group Insurance (fictional). Must be labeled fictional on the page.
- Same identity as the org profile banner (`.github/profile/banner.svg` in dashaun-group/.github): dark navy-to-forest gradient, faint grid, Spring green accent, service-mesh node motif, system font stack, monospace version pills. (User decision, 2026-12-14.)
- Writing rules: no em dashes, no hype words, none of the words "honest", "gap", "load-bearing", no "not X, it's Y" constructions.
- Trademark line: Spring, Spring Boot, and Spring Cloud are trademarks of Broadcom Inc. and/or its subsidiaries.

## Evidence on Hand

- The eight repositories and their READMEs in github.com/dashaun-group.
- The org profile and banner in dashaun-group/.github.
- No testimonials, ratings, prices beyond the sample data, customer counts, or press. Do not invent any.

## Product Principles

1. Fiction on the surface, truth underneath: every number on the page comes from the running services.
2. Down is normal. The page never looks broken when the backend is off.
3. Every section leads somewhere real: a repo, the live dashboard, or dashaun.com.
4. Respect the visitor's time; a phone in a conference hall is the hardest case.

## Accessibility & Inclusion

WCAG 2.2 AA contrast on the dark theme, keyboard-reachable controls, respects prefers-reduced-motion.
