# Security

## Reporting a vulnerability

Report privately through GitHub: **[Security → Report a vulnerability](https://github.com/volkanncicek/xiaomi-lightbar/security/advisories/new)**. Please do not open a public issue for a security problem.

This is a small single-maintainer project. Expect an acknowledgement within a week, and a fix released as a new version once the problem is confirmed. The advisory is published with the fix; if no fix has shipped 90 days after your report, you are free to disclose it yourself.

## Known limits

The bar's radio protocol has no authentication: anyone in radio range who knows or overhears the serial can control the bar. That is a property of the product, not something this component can fix. The Python packages in `uv.lock` are build tools for this repo's CI and never reach the firmware.
