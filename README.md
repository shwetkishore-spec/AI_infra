# GPU Health, Governance & Remediation Agent (Prototype)

**Live demo:** https://shwetkishore-spec.github.io/AI_infra/

A product prototype showing how an AI infrastructure management platform could monitor GPU fleets, enforce governance policies, and use an AI agent to remediate issues with human approval. Built as a single HTML file with simulated data; no backend or external libraries.

## The problem

Enterprises are investing heavily in GPUs for AI training and inference, but most can't answer basic questions:

- Are our GPUs healthy, and which ones are about to fail?
- How much of each GPU is actually doing work?
- Which team is using (or wasting) GPU capacity, and what does it cost?
- Can routine fixes happen safely without an engineer at 3 a.m.?

## What the prototype shows

**1. Health monitoring** (cluster of 4 servers × 8 NVIDIA H100 GPUs)
- Fleet map showing GPU utilisation next to SM activity, which exposes GPUs that look busy but are mostly idle
- Per-GPU detail mapped to workload, team and MIG layout
- Metrics modelled on NVIDIA DCGM: SM activity and occupancy, Tensor Core activity, HBM memory and bandwidth, temperature, power, ECC errors, remapped memory rows, NVLink errors, XID events
- 24-hour trends, including a rising ECC error curve that predicts a failure

**2. Governance**
- Team quotas and chargeback (GPUs vs quota, real use, 24-hour cost)
- 10 policies: idle reclaim, right-sizing inference to MIG slices, predictive failure drain, hardware fault isolation, thermal limits, NVLink health, team quotas, data placement, driver/firmware baseline, priority and pre-emption
- Live compliance status that updates as issues are fixed

**3. Remediation agent**
Each recommendation can be handed to an agent that works through:
Detect → Diagnose → Plan → Policy check → Approve → Execute → Verify → Record

- Low-risk fixes (e.g. reclaiming idle GPUs) are auto-approved by policy
- Medium/high-risk fixes on production pause for human **Approve / Reject**
- Every decision and action is written to an audit log
- The dashboard, policies and chargeback update after each fix

## Try it (2 minutes)

1. Open the live demo and look at the summary row: average GPU utilisation vs average SM activity.
2. Click **gpu-node-02/GPU1**: 99% utilisation but only 18% SM activity.
3. In Recommendations, click **Run agent** on *Reclaim 2 idle research GPUs*. It completes automatically (low risk); idle spend drops to ₹0.
4. Click **Run agent** on *Drain GPU5 on node-02*. It stops for approval. Click **Approve** and watch the workload move before the GPU is drained.
5. Scroll to **Policies** and the **Audit log** to see the changes recorded.

## Product thinking behind it

- **Measure real utilisation, not just "busy":** GPU utilisation only shows that a kernel was running; SM activity shows how much of the chip did work.
- **Build on standard telemetry:** NVIDIA DCGM as the data source; the value is mapping GPU health to workloads, teams and cost.
- **Proactive, not reactive:** predict failures from ECC trends and fix them in a maintenance window.
- **Trust through guardrails:** risk-based approval, human-in-the-loop for production, full audit trail.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Full prototype: health, governance and remediation agent |
| `index1.html` | Earlier version: health dashboard only |

## Note

All data is simulated and generated in the browser; agent actions are simulated and change nothing outside the page. Product names (NVIDIA H100, DCGM, MIG, Kubernetes, ServiceNow) are used only to make the scenario realistic.

---
Built by Shweta Shrivastava · Product Manager, cloud and AI infrastructure platforms · [LinkedIn](https://linkedin.com/in/shweta-shrivastava-32620945)
