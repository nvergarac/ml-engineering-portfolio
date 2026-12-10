# ADR-0001: Record decisions and keep company data out of the repository

- **Status:** Accepted
- **Date:** 2026-12-10

## Context

This portfolio uses real business problems from my current employer. The repository is
public, so it must show my work without exposing company data.

## Decision

1. Record significant technical decisions as ADRs in `docs/adr/`, using this template.
2. Keep all company data out of Git: real-data work runs in Microsoft Fabric; only code,
   synthetic data and anonymized metrics are published.

## Alternatives considered

- **Private repository:** safer, but recruiters can't see it, so it doesn't work as evidence.
- **Public repository with anonymized extracts:** rejected; anonymization mistakes are
  hard to undo once published.

## Consequences

- Notebooks must work with synthetic or sample data.
- Every published metric needs prior approval.

## What would invalidate this decision

Written company approval to publish a specific anonymized dataset.
