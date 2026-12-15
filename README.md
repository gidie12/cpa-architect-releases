# CPA Architect Editor

Part of the **CPA Architect** suite by Hessels IT Consultancy.

Desktop editor for ebXML CPA files (Collaboration Protocol Agreement, `cpp-cpa-2_0.xsd`), such as the CPAs of
Digikoppeling ebMS2. View, edit and validate parties, certificates, transports and collaboration roles without
hand-editing XML. **Free to use**; a license key adds the Pro features.

Formerly the CPA Editor ([gidie12/cpaEditor](https://github.com/gidie12/cpaEditor)): new versions are published here.

## Download

Get the latest version from [Releases](../../releases/latest):

- **Windows**: `CpaArchitectEditor.msi` (installer, also for rollout with Intune or SCCM) or `CpaArchitectEditor.exe`
  (runs without installation)
- **macOS**: `CpaArchitectEditor-macos.dmg` (Apple Silicon and Intel): open it and drag the app to Applications

The editor checks this page for new versions. Your license key is stored outside the program folder
(`%APPDATA%\CPA Architect` on Windows, `~/Library/Application Support/CPA Architect` on macOS), so it stays in place
when you install a new version.

## What's new

**2.1.0**

- Update a certificate in several CPAs at once (Pro): choose the renewed certificate and the CPAs, check the preview
  per CPA, and every updated CPA is saved with the next CPA ID (`…_V001` becomes `…_V002`). The original files are
  not changed.

## Free and Pro

| | Free | Pro |
|---|:---:|:---:|
| Open, edit, validate and save CPAs | ✓ | ✓ |
| Certificates, transports and collaboration roles | ✓ | ✓ |
| Show changes since loading | ✓ | ✓ |
| Anonymize a CPA for support or test data | ✓ | ✓ |
| New CPA from an existing one | | ✓ |
| Fix buttons for references to a missing id | | ✓ |
| Update a certificate in several CPAs at once | | ✓ |
| Workspace: all CPAs of a folder in one overview, with expiry and schema status (next version) | ✓ | ✓ |
| Git in the workspace: pull, commit and push (next version) | | ✓ |
| Team mode on git: claim a CPA, review and approve changes (planned) | | ✓ |
| More batch changes, such as endpoints and dates (planned) | | ✓ |

The free edition has no time limit. Enter a license key under **Help > License…** to unlock the Pro features; the key
is checked on your computer, without an internet connection. When a key expires, the editor continues as the free
edition. Buy a Pro license at [cpa-architect.app/editor](https://cpa-architect.app/editor).

## License

Copyright (c) 2026 Hessels IT Consultancy. All rights reserved. See [LICENSE](LICENSE).

This repository only publishes releases; the source code is not public.
