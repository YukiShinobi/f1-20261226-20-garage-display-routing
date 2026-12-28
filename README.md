# Garage display routing audit

> **Status:** Project concept and engineering specification, 28 December 2026. Implementation is pending.

Support technicians need to recover the correct role displays after a dock or workstation swap.

## Proposed workflow

**Input**

A seating plan, stable monitor identifiers, dock/output mapping and assignment snapshots.

**Output**

Missing, unexpected and swapped displays plus an operator-readable reconciliation list.

## First acceptance scenario

Two monitors exchanged between roles must appear as two mismatches even when the total display count is correct.

## Design boundaries

The tool will read supplied inventories only. It will not change display settings or connect remotely to workstations.

This is an independent, AI-assisted portfolio design for a motorsport-related workflow. The proposed scenario is synthetic and is a target for future tests.
