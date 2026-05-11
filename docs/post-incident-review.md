# Post-Incident Review: Week 5 Monday Deployment Incident

---

## 1. Incident Summary

During a scheduled investor demonstration, the deployment pipeline targeted the wrong environment. This resulted in a temporary disruption of the staging system and caused service unavailability for a short period before recovery actions were completed.

The system was restored to normal operation after rollback, but the incident exposed weaknesses in environment targeting controls.

---

## 2. Timeline

- 09:15 (estimated): Investor demonstration begins
- 09:16 (estimated): Deployment pipeline triggered
- 09:16–09:17 (estimated): Incorrect environment targeted by deployment
- 09:17 (estimated): Staging system becomes unavailable (~48 seconds impact)
- 09:18 (estimated): Issue detected by engineering team
- 09:18–09:19 (estimated): Rollback initiated
- 09:19 (estimated): Service restored and confirmed stable

---

## 3. Root Cause Analysis (5 Whys)

**Problem:** Deployment pipeline targeted the wrong environment during production-like demonstration.

1. Why did the system deploy to the wrong environment?  
   → Because the deployment script did not enforce strict environment selection validation.

2. Why was environment validation not enforced?  
   → Because environment variables were manually set and not locked in configuration.

3. Why were environment variables manually controlled?  
   → Because the pipeline design prioritized flexibility over strict safety controls.

4. Why was safety not prioritized in pipeline design?  
   → Because there was no enforced guardrail requiring explicit environment confirmation before deployment.

5. Why was there no guardrail?  
   → Because the deployment system lacked a formal approval or validation step before execution.

**Root Cause:** Missing enforcement layer ensuring explicit, validated environment targeting before deployment execution.

---

## 4. Contributing Factors

- Lack of environment lock/validation in deployment pipeline
- No pre-deployment confirmation gate
- Shared staging and deployment assumptions not enforced in code
- Human expectation that environment selection was implicit rather than explicit

---

## 5. What Went Well

- The rollback process executed successfully and restored service quickly
- Monitoring systems detected the issue within a short time window
- No permanent data loss occurred during the incident
- Engineers were able to identify and resolve the issue without escalation delays

---

## 6. Action Items

### Action 1: Enforce Environment Validation Gate
- **Owner:** DevOps Engineer
- **Action:** Add mandatory confirmation step before deployment executes
- **Timeline:** 1 week

---

### Action 2: Separate Environment Configuration Files
- **Owner:** Platform Engineer
- **Action:** Replace manual environment variables with locked configuration per environment
- **Timeline:** 2 weeks

---

### Action 3: Add Deployment Target Logging
- **Owner:** Backend Engineer
- **Action:** Log explicit deployment target in all pipeline runs for auditability
- **Timeline:** 1 week

---

### Action 4: Introduce Pre-Deployment Safety Check Script
- **Owner:** DevOps Engineer
- **Action:** Script verifies correct environment before any deployment begins
- **Timeline:** 1 week