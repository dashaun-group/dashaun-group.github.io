---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface brief: index.html (landing page)

Scope: the whole public landing page of DaShaun Group Insurance (fictional) at https://dashaun-group.github.io.
Mode: Persuade.
Audience: conference attendees and customers of the Advisor upgrade demo, often on a phone.
Job: understand the fictional insurer and the real platform behind it, follow the member story into the code, and open the live gateway dashboard when the demo is running.
Proof: the sample data the six services really return; the eight repositories; the live gateway when up.
Constraints: no forms or data collection; System Status only after a successful CORS health check; complete and polished when the backend is down; labeled fictional.

## Direction contract

THESIS: The insurer's coverage is drawn as the platform that delivers it. The banner's mesh becomes a working map of the six services, so the page refuses the category's smiling-family hero and quote form.

OWN-WORLD: The org banner's world at page scale: navy-to-forest gradient ground with a faint 40px grid, Spring green linework and nodes, white system-sans headlines, soft gray body, monospace pills only for IDs, amounts, and versions.

STORY: The visitor learns DaShaun Group Insurance covers drivers, sees the six services that make a policy work, opens Dana's quote, follows her year from quote to claim, sees the platform is real and upgradable, and goes to the code or, when live, the gateway dashboard.

FIRST VIEWPORT: Left five columns: headline, one line of subcopy, primary action "See Dana's quote" (selects the quote node and shows its slip), secondary link to the code, then the selected-service panel. Right seven columns: the node map, gateway at center, six services in orbit, registry below. Nav carries the System Status button only when live, and the gateway node gains a live ring.

FORM: dealt structure 2 of the round, ordered-list position 3; seed:e09775fbd754524c.

FINISH: "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"

Signature interaction: selecting a node draws the request path from the gateway to it as animated linework and updates the panel; arrow keys move between nodes.
