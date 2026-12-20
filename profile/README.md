# <img src="https://raw.githubusercontent.com/kuzelan/.github/main/profile/kuzelan.svg" alt="Kuzelan" width="390">

**How can you check exactly what an application is allowed to do?**

Imagine two applications using the same storage service. Each has a record called `settings`. One application changes the identifier in its request to name the other. What stops it reading the other application's record? How could someone outside the project check the answer?

Kuzelan is an open-source research project exploring application isolation with the [seL4 microkernel](https://sel4.systems/). We're investigating how to give each component only the access it needs and how to check that the running system grants exactly that access.

## What we want to show

- **A useful operation works.** An application can read its own record.
- **A forbidden operation fails.** Asking for another application's record reveals neither its contents nor whether it exists.
- **Others can check the result.** A reviewer can trace a claim to its assumptions, source revision, configuration and reproducible checks.

A proof about a read operation covers one part of that story. We also need evidence about who supplies the identity, which components can communicate and what permissions they actually receive.

## Get involved

We're at the research stage. There is no production release. Our first public work here is the community handbook. A useful starting point is to [suggest a sharper isolation example](https://github.com/kuzelan/.github/issues/new/choose) or identify an assumption a reviewer would need to check. Please report suspected vulnerabilities privately.

[Contributing](https://github.com/kuzelan/.github/blob/main/CONTRIBUTING.md) · [Community guidelines](https://github.com/kuzelan/.github/blob/main/CODE_OF_CONDUCT.md) · [Security reporting](https://github.com/kuzelan/.github/blob/main/SECURITY.md)
