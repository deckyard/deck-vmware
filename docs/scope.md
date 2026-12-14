<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# What is not here

- **A standalone ESXi™ host.** ESXi serves only the SOAP API (vSphere Web
  Services), which this deck does not speak. Manage ESXi hosts through the
  vCenter they belong to.
- **vCenter before 7.0 U2.** Those versions have only the older `/rest` API.
- **Snapshots, growing a disk and host maintenance mode.** The REST API
  has none of them, as far as we could find; they need the SOAP API.
- **Copying files into or out of the guest** and **OVF deployment** have no
  typed functions; reach them through `post`.
