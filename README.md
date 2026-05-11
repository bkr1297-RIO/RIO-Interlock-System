# RIO-Interlock-System

> **⚠️ LEGACY REPOSITORY — SUPERSEDED**
>
> The concepts in this repository have been absorbed into the canonical [`bkr1297-RIO/rio-protocol`](https://github.com/bkr1297-RIO/rio-protocol) specification.
>
> This repo is preserved for historical reference only. It represents early-stage thinking on governance interlocks that evolved into the full RIO Protocol.
>
> For the current system, see:
> - Protocol spec: [`rio-protocol`](https://github.com/bkr1297-RIO/rio-protocol)
> - Receipt layer: [`rio-receipt-protocol`](https://github.com/bkr1297-RIO/rio-receipt-protocol)
> - Observation layer: [`rio-system`](https://github.com/bkr1297-RIO/rio-system)

RIO Interlock System is a runtime governance layer that enforces structural seperation between AI generation, validation, and execution.  No component can both produce output and authorize action.  Every decision is logged before it executes.  Current AI deployments let the same system generate outputs and decide whether to act on them.  RIO fixes this structually by spliting those functions into isolated execution contexts with cryptographic binding between them.

See a functioning prototype here:
https://replit.com/@bkr1297/AI-Governance-System
