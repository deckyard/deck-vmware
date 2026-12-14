<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# Errors

Every failure the deck raises itself is a `vmware.VmwareError` (kind
`"vmware"`; the exceptions are below), with a message that starts with
`vmware:` and names the request, and the HTTP `status` vCenter
answered as a field (0 when there was no answer):

- a refused request: `vmware: POST /api/vcenter/vm/vm-42/power: HTTP 400 ALREADY_IN_DESIRED_STATE: Virtual machine is already powered on.`
  The error type and message are vSphere's own.
- a reply that is not JSON, a login without a session id, an empty object
  id, an API path that could leave the host, a name that matches no VM or
  several.

```jennifer
try {
    vmware.powerOn($c, "vm-42");
} catch (e) {
    io.printf("%s\n", $e.message);
}
```

Status 401 (`HTTP 401 UNAUTHENTICATED`) means the session has ended: log in
again, or let `vmware.ensureSession` do it. Branch on `$e.status`, not on the
message. The kinds every library shares keep their kind instead, as a plain
`Error` with the request in its message: a reply over its size cap is
`"limit"`, a request past its idle timeout `"timeout"`, a reply cut short
`"closed"`, a cancelled task `"cancelled"`. A vCenter that cannot be reached (connection refused or reset,
DNS, TLS, a close before any answer) is the `http` module's `net.NetError`
(kind `"net"`), passed on with its fields: `reason` says which, and `sent`
false means vCenter never got the request. Writes are never retried; `withRetries` retries only GETs answered 429 or 5xx.
