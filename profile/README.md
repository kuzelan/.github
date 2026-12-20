# <img src="https://raw.githubusercontent.com/kuzelan/.github/main/profile/kuzelan.svg" alt="Kuzelan" width="390">

## What if compromising an application didn't mean compromising the system?

Kuzelan is an open-source operating system research project built on the [seL4 microkernel](https://sel4.systems/). We're exploring how to build systems from independently isolated components and how to verify the boundaries between them.

You should be able to own and operate your infrastructure without having to trust every application, dependency or developer with the integrity of the entire machine.

Imagine you run a document service on your own server. You install a third-party converter to make thumbnails. Tomorrow, a malicious file gives an attacker complete control of the converter.

**What can the attacker do next?**

We want the converter to be able to read the document you gave it and return a thumbnail. It should have no way to open another document, read a signing key or make a network connection. And you should be able to check those limits against the system you actually run.

## Building on decades of research

The seL4 community has developed a capability-based microkernel with machine-checked proofs of correctness and security properties for [specific configurations](https://docs.sel4.systems/projects/sel4/verified-configurations.html). Its [research programme](https://sel4.systems/Research/) continues to explore how to build high-assurance systems.

A kernel can faithfully enforce the permissions it receives. **What if we gave the converter the wrong permissions?**

That's one of the questions Kuzelan takes on. We want to trace a policy from a developer's declaration through the services that implement it to the permissions installed on a real machine. Our aim is to reuse existing components and proofs where they apply, make the remaining assumptions visible and contribute improvements upstream.

## What we're exploring

- **Verifiable isolation.** Which components can communicate, share memory or influence one another?
- **Specialised services.** Can we verify small services independently and show that their guarantees still hold when we connect them?
- **Untrusted applications.** Can developers run ordinary code within enforceable limits, even when that code has a bug or behaves maliciously?
- **Multi-kernel computing.** Could independent seL4 instances share a multicore machine safely? What would have to isolate memory, devices and interrupts?
- **Deployment assurance.** Can an operator detect when an update grants access that nobody approved?

## How we work

We start with a useful operation, show what must be denied and deliberately break a boundary to see whether our checks catch it. We distinguish what we've proved from what we've tested, what we assume and what remains open. Our goal is for anyone to reproduce the evidence and challenge our conclusions.

Kuzelan is at the research stage. There is no production release. If you can think of a way the converter might reach another document, [share a research question](https://github.com/kuzelan/.github/issues/new/choose). Please report suspected vulnerabilities privately.

[Contributing](https://github.com/kuzelan/.github/blob/main/CONTRIBUTING.md) · [Community guidelines](https://github.com/kuzelan/.github/blob/main/CODE_OF_CONDUCT.md) · [Security reporting](https://github.com/kuzelan/.github/blob/main/SECURITY.md)
