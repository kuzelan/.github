# <img src="https://raw.githubusercontent.com/kuzelan/.github/main/profile/kuzelan.svg" alt="Kuzelan" width="390">

## What if you could mathematically demonstrate how your system behaves?

Kuzelan is an open-source systems research project built on the [seL4 microkernel](https://sel4.systems/).

We want people to be able to assemble their own computing environments from reusable components, independently verify their behaviour and permissions, and establish whether their guarantees hold when those components work together.

Our research explores how these guarantees can be preserved across different execution environments, from components sharing a single processor core to independent kernel instances and dynamically allocated pools of cores.

Imagine installing a thumbnail converter on your server. It needs one document and a way to return the result. If a malicious file takes over the converter, can it read the next person's document? Could a late reply send your thumbnail to someone else?

Our goal is to make those questions answerable even when nobody has proved the converter itself correct.

## Three foundations

### Formally verified foundations

The seL4 community has produced machine-checked mathematical proofs of correctness and security properties for [specific kernel configurations](https://docs.sel4.systems/projects/sel4/verified-configurations.html). We build on that [ongoing research](https://sel4.systems/Research/), reuse existing work where its assumptions fit and aim to contribute improvements upstream.

### Reusable services with checkable guarantees

Imagine choosing a pre-built storage service, message broker or resource allocator and getting a precise statement of what it does, the conditions it relies on and a way to check the proof yourself.

A storage service might prove that changing another user's data cannot affect the result of your read. A broker might prove that a reply goes only to the request that created it. An allocator might prove that it never hands out more memory than a component's budget allows.

**Do those guarantees still hold when we connect the services?** A correct storage service can return the wrong person's document if another component gives it the wrong identity. Checking how the pieces fit together is central to Kuzelan.

### Isolated application execution

We're exploring [WebAssembly (Wasm)](https://webassembly.org/docs/security/) as a portable way to run custom and third-party applications. The converter could receive just two operations, one to read its input and one to return a thumbnail. We'd still need to check how the runtime implements those operations, limits resource use and clears state between requests.

## The architecture we're exploring

```text
       Developer applications and third-party code
                            │
            Isolated runtimes (Wasm candidate)
                            │
              Capability-based interfaces
                ┌───────────┼───────────┐
             Storage     Messaging   Networking
                └───────────┼───────────┘
                   seL4 microkernel
                            │
                    Your hardware
```

This is a research design. A given application would receive only the interfaces it needs. We're also investigating when multiple seL4 instances on one machine would improve isolation and what would have to separate their memory, devices and interrupts.

## How far have we got?

Our first experiment is one read in a small Rust program. We used Verus to prove that the executable function follows its specification for every input in its defined domain. If the caller's row, identity, grant and request stay fixed, changing the other row cannot change the returned status or value. The experiment trusts the code that supplies the identity and grant. We then deliberately returned the wrong user's value. The program still compiled. Both the test and the proof caught the mistake.

That result covers one function on the host. Our separate seL4 experiments boot a Rust task. There is no production release. We have yet to connect these pieces, select a Wasm runtime or demonstrate the converter end to end.

## A small kernel of our own

[Kuzelan Kernel](https://github.com/kuzelan/kernel) is a separate, early experiment. It asks whether we can prove, down to the machine instructions, that a small RISC-V kernel keeps two clients apart while they share one read service. It uses no seL4 code and inherits no seL4 proofs.

So far it has proofs about single instructions and short sequences in a model of the processor. There is no running kernel yet. You can [replay the proofs](https://github.com/kuzelan/kernel/blob/main/docs/replay.md) on your own machine.

## Get involved

What assumption would you challenge first? [Share a research question](https://github.com/kuzelan/.github/issues/new/choose) or suggest a counterexample. Please report suspected vulnerabilities privately.

[Contributing](https://github.com/kuzelan/.github/blob/main/CONTRIBUTING.md) · [Community guidelines](https://github.com/kuzelan/.github/blob/main/CODE_OF_CONDUCT.md) · [Security reporting](https://github.com/kuzelan/.github/blob/main/SECURITY.md)
