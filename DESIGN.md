---
name: DaShaun Group Insurance
description: Landing page for a fictional insurer that runs on the dashaun-group Spring Boot demo platform.
colors:
  ink: "#0b1220"
  forest: "#132a1c"
  spring-green: "#6db33f"
  green-deep: "#14361f"
  green-soft: "#a7d98a"
  claim-amber: "#e0b04f"
  panel: "#0f1a24"
  line: "#243244"
  text: "#d1d5db"
  muted: "#9ca3af"
  white: "#f9fafb"
typography:
  display:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif"
    fontWeight: 700
    letterSpacing: "-0.035em"
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif"
    fontWeight: 400
  mono:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
rounded:
  pill: "999px"
  control: "10px"
  panel: "16px"
---

# Design System: DaShaun Group Insurance

## Overview

The site is the living map of the platform. A night-sky ground (ink fading to forest) carries a hairline grid, the same grid as the org banner, because the page is a map surface. The Spring green marks anything that is live or chosen: the gateway hub, the selected route, the primary action. The brand mark is a shield holding the six-spoke service mesh.

## Colors

- **ink → forest** is the only ground. It is a diagonal gradient, never a flat fill.
- **spring-green** is for the hub, the selected path, primary buttons, and links. Use it sparingly so the selection reads.
- **green-soft** is for mono service ids inside chips.
- **claim-amber** appears once, on the open claim in the timeline, because it is the only record that is still in review.

### Named Rules

- **Status earns its place.** The System Status button exists only after `/actuator/health` returns `UP` through CORS. There are no decorative pulses.

## Typography

System sans for display and body, mono for every record id, version, route, and service name. Display headings are tight (-0.035em); the second line of the hero is green.

## Layout

Hero is 5fr/7fr (copy and panel left, map right), and it stacks on mobile with the map between the CTAs and the panel. Sections are separated by generous vertical space, never by rules or cards.

## Shapes

Version and record chips are pills. Buttons are 10px controls. The service panel is the only bordered panel.

## Components

- **Map node:** a hollow green ring with a stroked glyph, name above, mono id below. When selected it fills green and the glyph turns ink.
- **Timeline entry:** mono date column, ring on a green rail, title, sentence, chips ending in the owning service chip (which selects that node on the map).
- **Upgrade pills:** the baseline pill (slate) and the target pill (green outline) joined by a green arrow.

## Do's and Don'ts

- Do label every person, policy, and amount as sample data.
- Do keep the System Status button hidden on any error.
- Don't add forms, sign-ups, or data collection.
- Don't use Spring logos; the trademark line stays in the footer.
