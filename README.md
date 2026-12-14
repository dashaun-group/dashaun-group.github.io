# dashaun-group.github.io

Landing page for **DaShaun Group Insurance**, the fictional insurer that runs on the [dashaun-group](https://github.com/dashaun-group) Spring Boot demo platform.

Live at **https://dashaun.group** (custom domain on GitHub Pages; https://dashaun-group.github.io redirects there).

- Static HTML and CSS, served by GitHub Pages from `main`. DNS for dashaun.group is on Cloudflare: A/AAAA records to GitHub Pages and `www` CNAME to dashaun-group.github.io, all DNS only (grey cloud) so GitHub can issue the certificate.
- The **System Status** button appears only when `https://api-gateway.dashaun.group/actuator/health` answers `UP` through CORS. The gateway allows this origin with `MANAGEMENT_ENDPOINTS_WEB_CORS_ALLOWED_ORIGINS=https://dashaun.group,https://dashaun-group.github.io` and `MANAGEMENT_ENDPOINTS_WEB_CORS_ALLOWED_METHODS=GET` (set as Cloud Foundry env vars, no code change). When the backend is down, the page is a plain landing page.
- `assets/` holds the logo mark, favicons, the social preview (`og-image.svg` is its source), and `avatar-1024.png` for the GitHub org avatar.
- `PRODUCT.md` and `DESIGN.md` describe the product and the design system.

DaShaun Group Insurance is fictional. Spring, Spring Boot, and Spring Cloud are trademarks of Broadcom Inc. and/or its subsidiaries.
