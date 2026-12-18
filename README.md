# UP CM-KAMAL — Public Vendor Portal & CSC Operator Desk

Static web application deployed publicly on **GitHub Pages** (`Master-Shubh/kamal-desk` -> `https://master-shubh.github.io/kamal-desk/`) with isolated Firebase Authentication + Firestore sync (`cm-kamal-desk`) and direct two-way Chrome Extension bridge (`CM-KAMAL Pro Shield v2.1.0`).

## Folder Structure (`csc_intake_portal/`)
| File | Audience | Purpose |
|---|---|---|
| `index.html` | Vendors / Citizens | Public login, WhatsApp/Name/Username/Password signup, quota/live status/queue token ETA, and step-aligned application intake form (`eligibility` gates + UP Districts + 16 Sectors + EPIC details). Hardened against inspect shortcuts, clickjacking, and bot automation. |
| `csc-operator.html` | CSC Operator Only (`noindex`) | Operator console (`Extension Connected` bridge, vendor profile grouping, 1-click queue sync to `cmkamal_shield_ext`, Live/Offline toggle, vendor user management, public signup toggle, and acknowledgement receipt sync). |
| `firestore.rules` | Firebase Console | Strict per-user (`ownerUid`) & operator role Firestore access rules. |
| `robots.txt` | Search Crawlers | Blocks `csc-operator.html` from crawler indexing (`Disallow: /csc-operator.html`). |

## How Website Deploys Without Mixing With Extension Code
- This workspace repo (`Master-Shubh/kamal`) keeps extension code (`cmkamal_shield_ext/`) **private** and separate.
- To publish ONLY `csc_intake_portal/` to the public `Master-Shubh/kamal-desk` repo, run from repo root:
  ```powershell
  powershell -ExecutionPolicy Bypass -File scripts/deploy_portal_desk.ps1
  ```
- That script first validates `tests/verify_csc_desk.js` (confirming `index.html` contains zero operator/extension secrets and `csc-operator.html` parity passes), then pushes only the 5 files inside `csc_intake_portal/` to `Master-Shubh/kamal-desk`.
