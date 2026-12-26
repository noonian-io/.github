# Noonian

Noonian is an open-source, self-hostable system for building business
applications — the kind of software an organization needs to run itself, and
should be able to own outright.

Applications are defined as **metadata**: entity definitions, layouts, access
rules, workflows and hooks are data in the application's own database, not code
scattered across a bespoke stack. That makes an app inspectable, modifiable and
portable by the people who depend on it, rather than only by whoever first built
it.

**Helix** is the platform's interface layer. It reads that same metadata —
layouts, views, menus and perspectives — and builds the application's screens
from it, across desktop, mobile and kiosk form factors, with no per-screen code.

## Status

Under active development, and not yet generally released.

The platform's packages are published on npm under the `@noonian` scope, at
version `0.2.0`. They are an early cut rather than a supported starting point: the public
source repositories, the documentation and the project website are still being
prepared, and there is no getting-started path yet that a newcomer could
reasonably follow.

So there is no source to clone here today, and please don't open issues against
an organization that has no public source repositories yet. When the source, the
docs and the example applications are ready, they will land here.

## License

Noonian is split across two sets of terms, and the split is deliberate.

- The **platform runtime** — the server components an application is hosted
  on — is **AGPL-3.0-or-later**, carrying an application exception so that
  applications *built on* Noonian are not themselves copyleft. Use it freely;
  modifications to the platform itself stay open.
- The **command-line developer tool** is likewise **AGPL-3.0-or-later**.
- The **SDK, client libraries and example applications** are **Apache-2.0**.

Exact per-package terms ship with the source, in each package's own `LICENSE`
file, and those files are the authority — this summary is not a grant.
