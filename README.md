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

**2.4.4**

- Workspace: when git has no password for the remote, Pull and Push ask for a user name and password or token,
  or for the passphrase of your SSH key, and try again. Git's credential manager remembers what works.
- Saving: the comment that lists the changes gets a language. After saving, **Show changes…** no longer shows the
  changes you saved.
- The save window is tidier, and long certificate lines are shortened.
- Update certificate in several CPAs: clearer **Save** options, with a warning when saving would fail.

**2.4.3**

- Certificates: **Up** and **Down** on each certificate card move it one place in its chain.
- A chain whose certificates are only out of order now says so in one clear message, with a **Put in order**
  button that puts it right (leaf first, then the certificate that issued it, up to the root).
- A root certificate is labelled Root wherever it sits in the chain.

**2.4.2**

- Certificates: the certificate that breaks a chain is marked on its own card, with a red border, the **Invalid**
  badge and the reason.
- Update certificate in several CPAs: **Replace for** limits the update to one partner. Only that partner's
  certificates are replaced; the other partners keep theirs.

**2.4.1**

- Reading a workspace is much faster (300 CPAs in well under a second).
- Update certificate in several CPAs: **this certificate:** can also pick an intermediate or root certificate. The
  result table is compact, with one row per CPA, an **Only problems** filter and a clear status.
- Save: tick **Save with a comment that lists the changes** to add a Comment with all changes, and **Save as
  `<CPA ID>.xml`** to name the file after the CPA ID.
- **Show changes…** is greyed out when there are no changes.
- An invalid certificate chain counts as an error: red in the workspace, in the **Errors** filter and on the
  Certificates tab.
- All hover texts have one clear style, and the version hover names the newest version ("v1 · 6 versions, newest
  v9").

**2.4.0**

- Workspace: the CPAs are shown in a tree of their folders (**Show folders** in the **…** menu turns it off). A
  search or filter that hides a ticked CPA unticks it, so a batch update only takes the CPAs you see. The "same ID"
  label is gone.
- Update certificate in several CPAs:
  - **this certificate:** replaces one certificate you pick from the CPAs, whatever its name, with the new one, for
    example the certificate of an old supplier in all production CPAs.
  - **Set the end date from the new certificate** and **Set the start date to now**.
  - Checks the chain of every replaced certificate: issuer, CA certificate, signature and validity.
  - The chosen files are listed with their folder, a **Save** section explains where the updated CPAs go and how
    they are named, and the table shows the file each CPA is saved as. The window stays within the screen.
- Certificates: the status is **Invalid** when the certificates of a chain do not belong together, with the reason
  under it.

**2.3.0**

- Workspace: CPAs with the same name (the CPA ID without its version, such as `…_V001` and `…_V002`) are recognised
  as versions of one CPA. Each row shows whether it is the newest version, an older one, or has the same CPA ID as
  another file. The **Newest** filter shows only the newest version per CPA, and the list can be sorted by CPA name
  with the newest version first.
- When you open a CPA that has a newer version in the workspace, the log says so.
- Certificates: the detail panel no longer overlaps the certificate list in narrow windows or next to the workspace,
  and its buttons wrap.
- The serial number of a certificate is shown as Windows shows it (for example `0098a621`); hover for the decimal
  number from the CPA.

**2.2.0**

- Workspace: open a folder (or git clone) and see all its CPAs in one panel, with the end date, the first
  certificate to expire and the schema status. Filters for expiring CPAs, errors and uncommitted changes; tick CPAs
  to update a certificate in all of them at once (Pro).
- Git in the workspace (Pro): pull, commit and push without leaving the editor.
- A new look: a header above the CPA, the workspace docked on the left and compact one-line fix messages.
- **Settings > Settings…**: choose from how many days before the end date a CPA counts as expiring.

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
| Workspace: all CPAs of a folder in one overview, with expiry and schema status | ✓ | ✓ |
| Git in the workspace: pull, commit and push | | ✓ |
| Team mode on git: claim a CPA, review and approve changes (planned) | | ✓ |
| More batch changes, such as endpoints and dates (planned) | | ✓ |

The free edition has no time limit. Enter a license key under **Help > License…** to unlock the Pro features; the key
is checked on your computer, without an internet connection. When a key expires, the editor continues as the free
edition. Buy a Pro license at [cpa-architect.app/editor](https://cpa-architect.app/editor).

## License

Copyright (c) 2026 Hessels IT Consultancy. All rights reserved. See [LICENSE](LICENSE).

This repository only publishes releases; the source code is not public.
