# kk-payments Service Level Objectives (SLO)

## 1. Overview

This document defines the Service Level Indicators (SLIs), Service Level Objectives (SLOs), and rollback thresholds for the kk-payments system. These definitions describe how system reliability is measured and when automated recovery actions are triggered.

All metrics are based on a 30-day rolling evaluation window.

---

## 2. Service Level Indicators (SLIs)

### 2.1 Availability SLI
- **Definition:** Percentage of successful responses from the payment service.
- **Measurement Source:** Nginx access logs + /health endpoint responses
- **Calculation:**
  Successful requests / Total requests × 100
- **Window:** 30 days rolling

---

### 2.2 Latency SLI
- **Definition:** Percentage of requests completed under 500ms.
- **Measurement Source:** Nginx request timing logs
- **Calculation:**
  Requests < 500ms / Total requests × 100
- **Window:** 30 days rolling

---

### 2.3 Error Rate SLI
- **Definition:** Percentage of failed payment transactions (HTTP 5xx or timeout).
- **Measurement Source:** Application logs + gateway responses
- **Calculation:**
  Failed transactions / Total transactions × 100
- **Window:** 30 days rolling

---

## 3. Service Level Objectives (SLOs)

| SLI Metric   | Target SLO (30-day window) |
|-------------|----------------------------|
| Availability | ≥ 99.9% uptime            |
| Latency      | ≥ 95% under 500ms         |
| Error Rate   | ≤ 0.1% failures           |

---

## 4. Rollback Thresholds

| SLI Metric   | Short-window Trigger Threshold | Action |
|-------------|-------------------------------|--------|
| Availability | < 99% over 5 minutes          | Trigger rollback |
| Latency      | > 10% requests over 1s        | Trigger rollback |
| Error Rate   | > 1% failures over 5 minutes  | Trigger rollback |

**Note:** Thresholds are intentionally stricter than SLO targets to enable early intervention before customer impact becomes significant.

---

## 5. What We Do NOT Commit To

### 5.1 External Network Stability
We do not guarantee performance during ISP-level outages or external network disruptions, as these are outside system control.

### 5.2 Third-Party Payment Gateway Behavior
We do not include third-party provider downtime or latency in our SLO calculations, as these systems are independently managed.

---

## 6. Summary

These SLOs define measurable, observable system reliability targets and ensure that automated rollback mechanisms are triggered before customer-impacting failure becomes widespread.