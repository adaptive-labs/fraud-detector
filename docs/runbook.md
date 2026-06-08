---
category: runbook
title: Fraud Detector runbook
description: On-call runbook for Fraud Detector.
related_entities:
  - fraud-detector
related_teams:
  - payments
---

# Fraud Detector runbook

On-call guide for `fraud-detector` (Payments, tier high).

## Alerts

- **fraud-detector-high-error-rate** — 5xx over 2% for 5m. Check upstream dependencies.
- **fraud-detector-latency** — p99 over SLO. Check resource saturation.

## Common issues

- **Pod OOMKilled** — check memory limits and recent traffic spikes.
- **Crashloop** — check the last deploy and roll back if needed.

## Escalation

Page the Payments on-call rotation.

