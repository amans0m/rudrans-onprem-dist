# Rudrans On-Premise — distribution host

This is a **distribution-only** repository. It contains **no source code**. It hosts
the large, publicly-downloadable artifacts used by the Rudrans On-Premise / Offline
edition — chiefly the VM **appliance image** (`RudransServer-<version>.ova`) that the
Windows installer (`RudransServerSetup-<version>.exe`) downloads at setup.

- The installers themselves (`.exe`, `.deb`) are served from the Rudrans admin portal.
- Downloading an appliance image does **not** grant access to anything: every install
  is activated **only** by a signed `.rudranskey` licence issued by Rudrans. Without a
  valid licence the server exposes **zero** features.

© Yugma Soft Private Limited — Rudrans. Appliance images are provided for licensed
Rudrans On-Premise customers.
