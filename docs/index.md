<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# @deckyard/vmware

A client for the vSphere™ Automation REST API of vCenter™: the JSON API under
`/api`, in vCenter 7.0 U2 and newer. `get`, `post`, `put`, `patch` and
`delete` reach every endpoint and return the reply as a `json.Value`. Typed
verbs cover the inventory (VMs, hosts, clusters, datacenters, datastores,
networks, folders, resource pools), creating, cloning, deploying and
deleting VMs, tasks, guest customization, CPU, memory, disks and NICs,
tags, VM power, the guest's addresses and identity, and running programs
in the guest.

**Infrastructure as Code (IaC).** VMs, their hardware, guest customization
and tags can be provisioned from a Jennifer program kept in version control
and reviewed like any other code. The create, clone and deploy verbs are not
idempotent, and `addDisk` and `addNic` add a device on every run. A
re-runnable script lists what exists first (`vms`, `disks`, `nics`, `tags`);
`setCpu` and `setMemory` can be applied again. There is no plan or diff step,
and the deck does not detect drift.

## Conventions

Snippets assume this import:

```jennifer
import "@deckyard/vmware/" as vmware;

def c as vmware.Client init vmware.client("vcenter.example.com");
$c = vmware.login($c, "administrator@vsphere.local", os.getEnv("VC_PASSWORD"));
io.printf("%s\n", vmware.version($c).version);
```

A `Client` is a value. `login`, `logout` and the `with*` functions return a
changed copy, so assign the result back to `$c`.

Objects are known by their managed object id: `vm-42`, `host-12`,
`domain-c8` (a cluster), `datastore-15`. The typed verbs take and return
these ids; names are not unique in vSphere.

## Guides

| Page | What it covers |
|---|---|
| [Connecting](connecting.md) | certificates, sessions, any endpoint |
| [Inventory and power](inventory.md) | VMs, power, creating, cloning and deleting, hosts and clusters |
| [Provisioning](provisioning.md) | cloning as a task, guest customization |
| [Hardware and tags](hardware.md) | CPU and memory, disks, network adapters, tags |
| [Inside the guest](guest.md) | addresses, running programs |
| [Errors](errors.md) | `VmwareError` and the error kinds |
| [What is not here](scope.md) | what the deck leaves out |

## Requirements

Jennifer 0.29.0 or newer, default `jennifer` binary: the deck needs the `net`
capability, which `jennifer-tiny` lacks.

## Trademarks

VMware™ and vSphere™ are trademarks of VMware LLC. vCenter™, ESXi™ and other
product and company names may be trademarks of their respective owners. They
are used only to identify the products this deck works with. This deck is an
independent project, not affiliated with, sponsored or endorsed by Broadcom
Inc. or VMware LLC.
