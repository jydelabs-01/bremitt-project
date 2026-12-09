# Bremitt Reliability Squad – Sprint 1–2 Milestones

## Overview

Squad 4 (Reliability) keeps Bremitt up and healthy: Tayo, Ayodeji, Jane (lead), Jide and Ore. In the first two weeks the squad sets the reliability targets and design that later sprints build on.

This plan covers Sprint 1 and Sprint 2.

## Milestones by sprint

By the end of Sprint 2, Bremitt has agreed SLOs, a monitoring design, a health check spec and basic AWS logging.

| Sprint | Milestone | Deliverable | Done when |
| --- | --- | --- | --- |
| **1** | SLOs and SLIs | Draft targets for API uptime, FX quote speed, payout success rate and callback processing time | All squads have reviewed the draft |
| **1** | Monitoring design | Choice of setup on AWS: self-hosted Prometheus, Grafana and Loki on EKS, or Amazon Managed Prometheus and Grafana | Decision written up and shared |
| **1** | Reliability folder | A folder in the baseline repo for dashboards, alerts and runbooks as code | Folder structure merged |
| **2** | Health check standard | `/health`, `/ready` and `/metrics` spec added to the containerization specs | Spec merged and agreed with Release |
| **2** | AWS logging basics | VPC Flow Logs, CloudTrail and CloudWatch log groups | Logs visible for the dev account |
| **2** | Alert channel | Team channel set up to receive alerts | A test alert arrives |
| **2** | SLO sign-off | Final SLOs | Assurance signs off |

## Dependencies on other squads

| Squad | What Reliability needs | By |
| --- | --- | --- |
| Release | Agreement on the health check spec | Sprint 2 |
| Runtime | Access to the AWS dev account for logging setup | Sprint 2 |
| Assurance | Review of the draft SLOs, then sign-off | Sprint 1; Sprint 2 |
