# Enforce Agent Compliance at Scale with Copilot Studio Kit

Automate compliance monitoring and enforcement for your Copilot Studio agents using the Compliance Hub. In this lab, you'll configure compliance thresholds, manage compliance cases, and set up automated enforcement actions—empowering administrators to maintain governance without slowing down innovation.

---

## 🧭 Lab Details

| Level | Persona | Duration | Purpose |
| ----- | ------- | -------- | ------- |
| 200 | Admin/Developer | 30 minutes | After completing this lab, participants will be able to configure compliance thresholds, manage compliance cases through their full lifecycle, and set up automated enforcement actions. Gain expertise in balancing agent innovation with organizational governance requirements. |

---

## 📚 Table of Contents

- [Why This Matters](#-why-this-matters)
- [Introduction](#-introduction)
- [Core Concepts Overview](#-core-concepts-overview)
- [Documentation and Additional Training Links](#-documentation-and-additional-training-links)
- [Prerequisites](#-prerequisites)
- [Summary of Targets](#-summary-of-targets)
- [Use Cases Covered](#-use-cases-covered)
- [Instructions by Use Case](#️-instructions-by-use-case)
  - [Use Case #1: Configure Compliance Policies and Thresholds](#-use-case-1-configure-compliance-policies-and-thresholds)
  - [Use Case #2: Manage Compliance Cases and Enforcement](#-use-case-2-manage-compliance-cases-and-enforcement)

---

## 🤔 Why This Matters

**Administrators and Governance Teams** - Struggling to keep up with the growing number of AI agents being created across your organization?

Think of compliance monitoring like a building's fire safety system:
- **Without the Compliance Hub**: Agents deployed with unknown configurations, no visibility into security risks, and manual reviews that can't keep pace with adoption
- **With the Compliance Hub**: Continuous automated monitoring, clear remediation workflows, and enforcement actions that protect the organization while empowering makers

**Common challenges solved by this lab:**
- "I have no visibility into which agents are configured securely across my tenant"
- "Makers create agents with 'No Authentication' and I don't find out until there's a security incident"
- "I can't manually review every agent—I need automated compliance enforcement"
- "I need clear SLAs and accountability when agents don't meet our governance standards"

**Spend 30 minutes now to establish automated compliance monitoring that scales with your organization's agent adoption.**

---

## 🌐 Introduction

As organizations scale their use of Copilot Studio, the number of agents grows rapidly—often outpacing administrators' ability to manually review each one. The Compliance Hub solves this by implementing continuous compliance monitoring: agents are created freely within product guardrails, but compliance is enforced post-creation based on configurable risk thresholds.

**Real-world example:** A financial services company has 50+ makers building Copilot Studio agents for various departments. Without centralized governance, several agents are deployed with "No Authentication" and access to sensitive customer data. The Compliance Hub automatically detects these configurations, creates compliance cases, notifies makers with remediation steps, and—if not resolved within the SLA—quarantines the agents to prevent unauthorized access.

This lab teaches you to implement enterprise-grade compliance monitoring that balances innovation velocity with governance requirements.

---

## 🎓 Core Concepts Overview

| Concept | Why it matters |
|---------|----------------|
| **Compliance Thresholds** | Configurable rules that define what constitutes a compliance violation (e.g., agents with no authentication, excessive knowledge sources), enabling automated detection of risky configurations |
| **Compliance Cases** | Automatically created records that track violations from detection through remediation, providing accountability and audit trails for governance |
| **Enforcement Actions** | Automated responses (Manual Review, Quarantine, Delete) triggered when compliance issues aren't resolved within SLA, ensuring non-compliant agents don't reach end users |
| **SLA Management** | Configurable time windows that give makers fair opportunity to remediate issues while ensuring timely enforcement of governance policies |

---

## 📄 Documentation and Additional Training Links

* [Copilot Studio Kit Compliance Hub Documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/kit-configure-compliance-hub)
* [Power CAT Copilot Studio Kit GitHub Repository](https://github.com/microsoft/Power-CAT-Copilot-Studio-Kit)
* [Copilot Studio Kit Overview](https://aka.ms/CopilotStudioKit)
* [Agent Inventory Documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/kit-agent-inventory)

---

## ✅ Prerequisites

* Access to a Microsoft Power Platform environment with Copilot Studio enabled.
* System Administrator role in the target environment.
* The Copilot Studio Kit installed with Agent Inventory configured (see the [Copilot Studio Kit lab](../copilot-studio-kit/README.md) for initial setup).
* Microsoft Teams available for notification functionality.

---

## 🎯 Summary of Targets

In this lab, you'll establish automated compliance monitoring for Copilot Studio agents. By the end of the lab, you will:

* Configure compliance thresholds that define what constitutes a violation.
* Set up enforcement actions and SLA timers for each risk level.
* Review the compliance dashboard and understand key performance indicators.
* Walk through the compliance case lifecycle from detection to resolution.
* Understand the maker experience when receiving compliance notifications.

---

## 🧩 Use Cases Covered

| Step | Use Case | Value added | Effort |
|------|----------|-------------|--------|
| 1 | [Configure Compliance Policies and Thresholds](#-use-case-1-configure-compliance-policies-and-thresholds) | Establishes automated detection of non-compliant agent configurations | 15 min |
| 2 | [Manage Compliance Cases and Enforcement](#-use-case-2-manage-compliance-cases-and-enforcement) | Delivers end-to-end case lifecycle management with automated enforcement | 15 min |

---

## 🛠️ Instructions by Use Case

---

## 🧱 Use Case #1: Configure Compliance Policies and Thresholds

Define the compliance rules and enforcement policies that govern agent behavior across your organization.

| Use case | Value added | Estimated effort |
|----------|-------------|------------------|
| Configure Compliance Policies and Thresholds | Establishes automated detection of non-compliant agent configurations | 15 minutes |

**Summary of tasks**

In this section, you'll learn how to access the Compliance Hub, configure compliance thresholds, and set up enforcement actions with SLA timers.

**Scenario:** You're an administrator responsible for governing Copilot Studio agents across your organization. You need to ensure that agents meet security and compliance standards—particularly around authentication, knowledge source limits, and data access—without manually reviewing each one.

### Objective

Configure compliance thresholds and enforcement actions that automatically detect and respond to non-compliant agent configurations.

---

### Step-by-step instructions

#### Access the Compliance Hub

1. **Open** the Copilot Studio Kit application in your environment.

2. **Navigate** to the **Compliance Hub** section in the left navigation menu. You'll see the compliance dashboard with KPIs including Total Agents, Open Cases, and SLA Breaches.

> [!TIP]
> The dashboard provides an at-a-glance view of your organization's compliance posture. Use it to quickly identify trends and areas requiring attention.

#### Configure Compliance Thresholds

3. **Navigate** to the **Settings** page within the Compliance Hub.

4. **Review** the **Threshold Config** table. Each row defines a compliance rule by specifying:
   - **Filter Column**: The agent property being evaluated (e.g., `cat_enduserauthenticationtype`)
   - **Filter Operator**: The comparison operator (Equals, Not Equals, Contains, Greater Than, Less Than)
   - **Default Value**: The value that triggers a violation (e.g., `No Authentication`)
   - **Risk Level**: The severity assigned to the violation (Low, Medium, High)

5. **Create a new threshold** by clicking **+ New** in the Threshold Config table. Configure it as follows:

   | Field | Value |
   |-------|-------|
   | Filter Column | `cat_enduserauthenticationtype` |
   | Filter Operator | `Equals` |
   | Default Value | `No Authentication` |
   | Risk Level | `High` |

> [!IMPORTANT]
> This threshold flags any agent using "No Authentication" as a high-risk violation. This is a critical security configuration since agents without authentication are publicly accessible.

6. **Save** the threshold configuration.

#### Configure Enforcement Actions

7. **Navigate** to the **Action Policies** table in Settings.

8. **Review and configure** enforcement actions for each risk level:

   | Risk Level | SLA Days | Enforcement Action | Description |
   |------------|----------|--------------------|-------------|
   | Low | 10 | Manual Review | Admin receives notification to review |
   | Medium | 5 | Quarantine | Agent is disabled if not remediated |
   | High | 3 | Delete | Agent is permanently deleted if not remediated |

> [!TIP]
> Start with longer SLA windows and less aggressive enforcement actions during initial rollout. You can tighten policies as your organization matures in its compliance practices.

#### Configure Environment Variables

9. **Review** the critical environment variables on the Settings page:

   | Variable | Description |
   |----------|-------------|
   | **Admin Approval Before Maker Notification** | When enabled, admins must approve before makers are notified. Recommended during initial setup. |
   | **Case Intake SLA** | Time window for case intake (default: 3 days) |
   | **Case Review SLA** | Time window for admin review (default: 5 days) |
   | **Send Case Alerts To Maker Via Teams** | Enables Teams notifications for makers |

> [!IMPORTANT]
> Keep **Admin Approval Before Maker Notification** enabled during initial configuration. This prevents excessive notifications while you fine-tune your thresholds. Once you've validated your policies, disable this setting to enable fully automated compliance enforcement.

---

### 🏅 Congratulations! You've completed Compliance Policy Configuration!

---

### Test your understanding

**Key takeaways:**

* **Threshold-Based Detection** – Compliance violations are defined as configurable filters on agent properties, enabling flexible and organization-specific governance rules
* **Risk-Level Enforcement** – Different risk levels trigger different enforcement actions, allowing proportional responses to compliance issues
* **Progressive Rollout** – The "Admin Approval Before Maker Notification" toggle enables safe initial deployment by letting admins validate policies before full automation

**Lessons learned & troubleshooting tips:**

* Start with a small number of thresholds and expand as you understand your organization's compliance patterns
* Test thresholds against your existing agent inventory before enabling automated enforcement
* Remember that enforcement actions are irreversible—especially "Delete"—so configure with care

**Challenge: Apply this to your own use case**

* What agent configurations pose the highest security risk in your organization?
* How would you balance strict enforcement with maker productivity?
* What SLA timers make sense for your team's capacity to review and remediate compliance cases?

---

---

## 🔄 Use Case #2: Manage Compliance Cases and Enforcement

Walk through the compliance case lifecycle from detection through resolution, and understand both the admin and maker experiences.

| Use case | Value added | Estimated effort |
|----------|-------------|------------------|
| Manage Compliance Cases and Enforcement | Delivers end-to-end case lifecycle management with automated enforcement | 15 minutes |

**Summary of tasks**

In this section, you'll learn how to review compliance cases, understand the maker notification and remediation workflow, and monitor enforcement actions.

**Scenario:** Your compliance thresholds are configured and the daily compliance scan has run. Several agents have been flagged as non-compliant, and you need to manage the resulting cases through the full lifecycle.

### Step-by-step instructions

#### Review the Compliance Dashboard

1. **Navigate** to the **Compliance Hub** dashboard. Review the key performance indicators:
   - **Total Agents**: Number of agents being monitored
   - **Open Cases**: Active compliance violations requiring attention
   - **SLA Breaches**: Cases that have exceeded their remediation window
   - **Risk Distribution**: Breakdown of cases by risk level (High, Medium, Low)

2. **Click** on **Inventory** to view the full list of agents and their compliance status. Each agent shows its current compliance state and any associated cases.

#### Manage a Compliance Case

3. **Navigate** to the **Cases** view and select an open compliance case to examine its details.

4. **Review** the case information:
   - **Agent Name**: The non-compliant agent
   - **Risk Level**: Severity of the violation
   - **Violation Details**: The specific threshold that was breached
   - **SLA Deadline**: When automated enforcement will trigger
   - **Case Status**: Current state of the case (Open, In Review, Remediated, Enforced)

5. If **Admin Approval Before Maker Notification** is enabled, click **Send Notification** to alert the maker. This starts the SLA countdown and sends notifications via Teams and/or Outlook.

> [!TIP]
> The maker receives a clear notification explaining which agent is non-compliant, what the violation is, and what steps they need to take to remediate. This guided experience helps makers resolve issues quickly without requiring admin intervention.

#### Understand the Maker Remediation Workflow

6. **Review** the maker's experience when they receive a compliance notification:
   - The maker receives a Teams/Outlook notification with the case details
   - They can view the non-compliant agent configuration
   - They provide a business justification and confirm ownership
   - They update the agent configuration to meet compliance requirements
   - The next compliance scan verifies the remediation

> [!IMPORTANT]
> If the maker who created the agent has left the organization, ownership is automatically reassigned to the environment system administrator.

#### Monitor Enforcement Actions

7. **Return** to the compliance dashboard and review cases approaching their SLA deadlines.

8. **Understand** what happens when an SLA expires:
   - **Manual Review**: Admin receives a reminder notification; no automated action is taken
   - **Quarantine**: The agent is automatically disabled—end users can no longer interact with it, but the maker can still edit and fix compliance issues
   - **Delete**: The agent is permanently removed from the environment (this action cannot be undone)

> [!IMPORTANT]
> Quarantined agents can be restored once the maker remediates the compliance violation and the case is resolved. Deleted agents cannot be recovered.

9. **Review** the case summary email functionality. Configure the **Case Summary Email Frequency** to receive regular digests of compliance activity (default: Weekly).

---

### 🏅 Congratulations! You've completed Compliance Case Management!

---

### Test your understanding

* How does the SLA-based enforcement model balance maker autonomy with organizational compliance requirements?
* What is the difference between Quarantine and Delete enforcement actions, and when would you use each?
* How would you handle a situation where a high-risk agent is business-critical but doesn't meet compliance thresholds?

**Challenge: Apply this to your own use case**

* Map your organization's existing compliance requirements to Compliance Hub thresholds
* Design an SLA strategy that accounts for your team's capacity and response times
* Plan a communication strategy for rolling out compliance monitoring to your maker community

---

## 🏆 Summary of learnings

True learning comes from doing, questioning, and reflecting—so let's put your skills to the test.

To maximize the impact of the Compliance Hub:

* **Start with Visibility** – Use the Agent Inventory and compliance dashboard to understand your current posture before configuring enforcement actions
* **Progressive Enforcement** – Begin with "Admin Approval" mode and longer SLAs, then tighten as your organization matures
* **Proportional Response** – Match enforcement severity to risk level: manual review for low risk, quarantine for medium, and delete only for the highest-severity violations
* **Clear Communication** – Ensure makers understand the compliance requirements and remediation steps before enabling automated enforcement
* **Continuous Refinement** – Regularly review threshold configurations and enforcement outcomes to optimize your compliance policies

---

### Conclusions and recommendations

**Compliance Hub golden rules:**

* Configure Agent Inventory first—the Compliance Hub depends on accurate agent data to detect violations
* Keep "Admin Approval Before Maker Notification" enabled during initial rollout to validate your thresholds
* Test your thresholds against existing agents before enabling automated enforcement to avoid unexpected disruptions
* Use the weekly case summary emails to stay informed about compliance trends without constant dashboard monitoring
* Document your compliance thresholds and share them with makers so they understand expectations upfront
* Review and update thresholds quarterly as your organization's security requirements and agent patterns evolve

By following these principles, you'll maintain strong governance across your Copilot Studio agent portfolio while enabling makers to innovate freely within well-defined guardrails.

---
