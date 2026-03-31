---
paths:
  - "**/*.ts"
  - "**/*.tsx"
---
# Security — HK Education App

## Before Any Commit
- [ ] No hardcoded secrets or API keys
- [ ] All external links use `rel="noopener noreferrer"`
- [ ] No XSS vectors (user input rendered safely)
- [ ] Source URLs are legitimate EDB/CHSC government links

## External Links
This app links to government websites. Verify URLs are:
- EDB: `edb.gov.hk`
- CHSC: `chsc.hk`
- GovHK: `info.gov.hk`
- School websites (verify domain matches school)

## Data
- School data is static — no API keys needed
- No user accounts or authentication
- No personally identifiable information stored
- Build script runs locally only (no network calls)
