# Copilot instructions for OpcUaAddressSpaceChecker

> This repository contains a **.NET 11 global tool**, xUnit tests, and an Aspire
> AppHost for Docker-based integration tests.

## Project intent

`OpcUaAddressSpaceChecker` is intended to inspect / validate an **OPC UA server's
address space** (nodes, references, types, namespaces). Treat OPC UA domain
correctness as a first-class concern, not an afterthought.

## Tech stack

- Language/runtime: **.NET** (the `.gitignore` is derived from GitHub's
  `Dotnet.gitignore`).
- OPC UA client work is expected to use the OPC Foundation **UA-.NETStandard**
  stack (`OPCFoundation.NetStandard.Opc.Ua.*` NuGet packages).

## Build / test / run

Canonical commands:

```sh
dotnet restore
dotnet build OpcUaAddressSpaceChecker.slnx -c Release --no-restore
dotnet test -c Release --no-build -- --filter-not-trait "Category=Integration"
dotnet run --project src/OpcUaAddressSpaceChecker -- --help
```

Run a single xUnit test:

```sh
dotnet test -- --filter-method "Namespace.ClassName.TestMethod"
```

Set `UA_NODESET_DIR` to the UA-Nodeset checkout for tests that use companion
specifications. Run `dotnet test -- --filter-trait "Category=Integration"` to
run the integration tests. They also require Docker, PowerShell, and network
access to prepare the server images.

## Local OPC UA / domain resources (available on this machine)

- **OPC UA Companion spec nodesets** are cloned locally at `C:\ode\UA-Nodeset`
  (`NodeSet2.xml` files) — read these for NodeId / namespace / type info instead
  of fetching from GitHub.

## Conventions

- This is an OPC UA client-side tool: be careful with encoding limits. OPC UA
  `MaxArrayLength` (Part 6 §5.2.2.15) applies to *every* decoded array,
  including service arrays like `nodesToRead`. Cap batch sizes by
  `min(OperationLimits.MaxNodesPerXxx, MaxArrayLength)` — not by the operation
  limit alone — or servers may return `BadEncodingLimitsExceeded`.

<!--
As the codebase grows, replace the placeholders above with the real solution
layout, actual build/lint/test commands (verified by running them), and any
architecture spanning multiple files. Remove anything that stops being true.
-->

