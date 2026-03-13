# Supercharge Your Agents with the Copilot Studio Kit Component Library

Add powerful, pre-built capabilities to your Copilot Studio agents using the Component Library. In this lab, you'll install reusable components—including document extraction, research pipelines, executive brief generation, and ServiceNow integration—and wire them into your agents as ready-to-use tools.

---

## 🧭 Lab Details

| Level | Persona | Duration | Purpose |
| ----- | ------- | -------- | ------- |
| 200 | Maker/Developer | 30 minutes | After completing this lab, participants will be able to install the Component Library, add pre-built components to their agents, and configure multi-stage AI pipelines for research and executive brief generation. Gain expertise in extending agent capabilities with reusable component collections. |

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
  - [Use Case #1: Install and Add Components to Your Agent](#-use-case-1-install-and-add-components-to-your-agent)
  - [Use Case #2: Use the Research Component in Action](#-use-case-2-use-the-research-component-in-action)

---

## 🤔 Why This Matters

**Makers and Developers** - Tired of rebuilding the same capabilities from scratch every time you create a new agent?

Think of the Component Library like a toolkit for a carpenter:
- **Without the Component Library**: Every agent starts from zero—you manually build document parsing, research workflows, and integrations, duplicating effort across every project
- **With the Component Library**: Drop in pre-built, tested components that instantly give your agent powerful capabilities like document extraction, multi-source research, and executive brief generation

**Common challenges solved by this lab:**
- "I need my agent to extract data from uploaded documents but don't know where to start"
- "Building a research pipeline from scratch takes weeks—I need something ready to use"
- "I want my agents to generate executive briefs but the AI orchestration is complex"
- "I need reusable components that work consistently across multiple agents"

**Spend 30 minutes now to unlock enterprise-grade AI capabilities that would take weeks to build from scratch.**

---

## 🌐 Introduction

The Component Library extends the Copilot Studio Kit with a curated set of pre-built, reusable components packaged as component collections. Each component encapsulates complex AI workflows—document extraction, multi-stage research pipelines, and system integrations—into simple, plug-and-play building blocks that any maker can add to their agents.

**Real-world example:** A consulting team needs their agents to produce comprehensive research reports for client engagements. Instead of building a research pipeline from scratch—which would require designing prompts, orchestrating web searches, and formatting citations—they install the Research Component from the library. Within minutes, their agent can accept a research topic, execute a 3-stage AI pipeline (planning → synthesis → finalization), and deliver a polished report with inline citations.

This lab teaches you to leverage the Component Library to dramatically accelerate agent development while maintaining consistent quality across your organization.

---

## 🎓 Core Concepts Overview

| Concept | Why it matters |
|---------|----------------|
| **Component Collections** | Packaged sets of topics, prompts, and flows that can be imported into any environment and added to agents—enabling modular, reusable development |
| **AI Builder Prompts** | Pre-configured prompt templates that power document extraction, content synthesis, and other AI capabilities within components |
| **Multi-Stage Pipelines** | Orchestrated workflows (e.g., plan → synthesize → finalize) that chain multiple AI operations for complex tasks like research and executive briefs |
| **Tool-Initiated Components** | Components that the agent orchestrator automatically invokes when the user's intent matches the component's description, requiring no manual topic routing |

---

## 📄 Documentation and Additional Training Links

* [Copilot Studio Kit Component Library Documentation](https://github.com/microsoft/Power-CAT-Copilot-Studio-Kit/blob/main/COMPONENT_LIBRARY.md)
* [Component Collections in Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/authoring-export-import-copilot-components)
* [Copilot Studio Kit Overview](https://aka.ms/CopilotStudioKit)
* [AI Builder Prompts Documentation](https://learn.microsoft.com/ai-builder/prompts-overview)

---

## ✅ Prerequisites

* Access to a Microsoft Power Platform environment with Copilot Studio enabled.
* AI Builder credits available in your environment (required for prompt-based components).
* The Copilot Studio Kit base solution installed (see the [Copilot Studio Kit lab](../copilot-studio-kit/README.md) for initial setup).
* A Copilot Studio agent to add components to (or the ability to create one).

---

## 🎯 Summary of Targets

In this lab, you'll install and use the Component Library to enhance your agents with pre-built capabilities. By the end of the lab, you will:

* Install the Component Library solutions into your environment.
* Add component collections to an existing Copilot Studio agent.
* Understand the available components: Document Extraction, Content Synthesizer, Research, Executive Brief, and ServiceNow.
* Test the Research Component's 3-stage AI pipeline to generate a comprehensive report.
* Know how to customize component behavior through input parameters.

---

## 🧩 Use Cases Covered

| Step | Use Case | Value added | Effort |
|------|----------|-------------|--------|
| 1 | [Install and Add Components to Your Agent](#-use-case-1-install-and-add-components-to-your-agent) | Enables your agents with pre-built AI capabilities in minutes | 15 min |
| 2 | [Use the Research Component in Action](#-use-case-2-use-the-research-component-in-action) | Demonstrates a multi-stage AI pipeline that generates comprehensive research reports with citations | 15 min |

---

## 🛠️ Instructions by Use Case

---

## 🧱 Use Case #1: Install and Add Components to Your Agent

Install the Component Library and add reusable component collections to your Copilot Studio agent.

| Use case | Value added | Estimated effort |
|----------|-------------|------------------|
| Install and Add Components to Your Agent | Enables your agents with pre-built AI capabilities in minutes | 15 minutes |

**Summary of tasks**

In this section, you'll learn how to import the Component Library solutions, understand the available components, and add component collections to your agent.

**Scenario:** You're a maker building a Copilot Studio agent for your team. You need the agent to handle document extraction and generate research reports—capabilities that would take weeks to build manually. The Component Library has these ready to go.

### Objective

Install the Component Library and add pre-built components to your Copilot Studio agent.

---

### Step-by-step instructions

#### Understand the Component Library Structure

1. **Review** the available components in the Component Library. The library ships across three solutions:

   | Solution | Components | Connections Required |
   |----------|-----------|---------------------|
   | **CopilotStudioKit_Components** (Base) | Document Extraction, Content Synthesizer, Research Component, Executive Brief Generator | Dataverse |
   | **CopilotStudioKit_ServiceNow_Components** | ServiceNow Ticket Assistant (5 topics) | Dataverse, ServiceNow |

> [!TIP]
> The base solution contains all AI-powered components that only require a Dataverse connection. The ServiceNow solution is separate because it requires an additional ServiceNow connection reference during import.

#### Import the Component Library Solutions

2. **Navigate** to [make.powerapps.com](https://make.powerapps.com) and select your target environment.

3. Go to **Solutions** > **Import solution** > **Browse** and select the **CopilotStudioKit_Components** managed solution file.

4. **Follow** the import wizard. When prompted, configure the **Dataverse** connection reference.

5. **Wait** for the import to complete successfully.

> [!IMPORTANT]
> Use the **managed** solution to add components to your agents without modification. Only use the unmanaged solution if you need to edit component internals. Any edit to an unmanaged component applies to **every agent** that uses that component in the same environment.

#### Add Component Collections to Your Agent

6. **Open** your Copilot Studio agent in [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com).

7. Navigate to the **Tools** section (or **Topics** depending on your agent's configuration).

8. Select **Add a tool** (or **Add component collection**) and browse the available component collections from the library.

9. **Add** the following component collections to your agent:
   - **Document Extraction Component**
   - **Research Component**

10. **Update your agent's instructions** to tell the agent how and when to use the new components. For example:

    ```
    When a user asks you to research a topic, use the Research Component to generate a comprehensive research report.
    When a user uploads a document, use the Document Extraction Component to parse and extract key fields.
    ```

> [!TIP]
> Tool-initiated components are automatically invoked when the user's intent matches the tool description. You can enhance this by adding explicit instructions in your agent's system prompt.

11. **Save and publish** your agent.

---

### 🏅 Congratulations! You've installed and configured the Component Library!

---

### Test your understanding

**Key takeaways:**

* **Modular Architecture** – Each component is packaged as its own component collection, so you install only what you need
* **Managed vs. Unmanaged** – Managed solutions protect component integrity; unmanaged allows customization but affects all agents in the environment
* **Connection References** – Components require specific connections (Dataverse for AI components, ServiceNow for ticket management) configured during import

**Lessons learned & troubleshooting tips:**

* Ensure AI Builder credits are available before importing—prompt-based components won't function without them
* If components don't appear after import, verify the solution import completed successfully in the Solutions hub
* Use the managed solution unless you have a specific need to modify component internals

**Challenge: Apply this to your own use case**

* Which components would provide the most immediate value for your team's agents?
* How would you structure agent instructions to effectively leverage multiple components together?
* What custom extraction schemas would you define for your organization's document types?

---

---

## 🔄 Use Case #2: Use the Research Component in Action

Test the Research Component's 3-stage AI pipeline and explore the Executive Brief Generator to see how multi-stage orchestration produces polished outputs.

| Use case | Value added | Estimated effort |
|----------|-------------|------------------|
| Use the Research Component in Action | Demonstrates a multi-stage AI pipeline that generates comprehensive research reports with citations | 15 minutes |

**Summary of tasks**

In this section, you'll test the Research Component end-to-end, examine the 3-stage pipeline flow, and explore the Executive Brief Generator as a complementary capability.

**Scenario:** Your agent now has the Research Component installed. A user wants to understand the latest trends in a specific topic area. You'll test the full pipeline and see how the component plans, synthesizes, and finalizes a comprehensive report.

### Step-by-step instructions

#### Test the Research Component

1. **Open** your agent in the Copilot Studio **Test** pane.

2. **Type** a research request, such as:

   ```
   Research the current state of AI adoption in healthcare
   ```

3. **Observe** the 3-stage pipeline in action:
   - **Stage 1 — Research Planner**: The component creates a structured research plan with sections and search queries
   - **Stage 2 — Content Synthesizer**: For each section, it searches web sources and generates content with inline citations
   - **Stage 3 — Report Finalizer**: All sections and citations are compiled into a polished, cohesive report

4. **Review** the generated report. Notice:
   - The report is organized **by theme**, not by source
   - Inline `[n]` citation markers reference specific sources
   - A **Key Takeaways** section provides 3-5 actionable bullet points
   - A **confidence assessment** footer indicates data quality and recency

> [!TIP]
> You can customize the Research Component's behavior using optional input parameters:
> - **Additional Instructions**: Focus areas or constraints (e.g., "Focus on North American markets")
> - **Instructions For Information Compiler**: Controls section style and length (default: "Simple style, 200 words max")
> - **Instructions For Report Finalizer**: Controls how the final report is assembled

#### Explore the Executive Brief Generator

5. **Test** the Executive Brief Generator by typing:

   ```
   Create an executive brief on AI adoption strategy for mid-market companies
   ```

6. **Compare** the output with the Research Component's report. The Executive Brief Generator:
   - Uses the same Content Synthesizer component (shared Stage 2)
   - Produces **decision-oriented summaries** rather than comprehensive research
   - Is optimized for **stakeholder consumption** (board meetings, project updates, quarterly reviews)

> [!IMPORTANT]
> Both the Research Component and Executive Brief Generator share the Content Synthesizer as their Stage 2 module. This shared architecture ensures consistent citation quality and synthesis standards across both pipelines.

#### Explore the Document Extraction Component

7. **Test** the Document Extraction component by uploading a document (e.g., an invoice or contract) to your agent.

8. **Review** the extracted structured data. The component uses AI Builder to parse and extract fields based on a configurable schema.

> [!TIP]
> Define custom extraction schemas to match your organization's document types. For example, an invoice schema might include fields like `vendor_name`, `invoice_number`, `date`, `total_amount`, and `line_items`.

---

### 🏅 Congratulations! You've used the Component Library's AI pipelines!

---

### Test your understanding

* How does the 3-stage pipeline architecture (plan → synthesize → finalize) improve research quality compared to a single-prompt approach?
* What is the role of the shared Content Synthesizer component, and why is it beneficial to share it across pipelines?
* How would you customize the Research Component's parameters for different use cases (e.g., competitive analysis vs. policy review)?

**Challenge: Apply this to your own use case**

* Identify three research topics relevant to your organization that the Research Component could address
* Design a custom extraction schema for a document type commonly used in your team
* Plan how you would combine multiple components (Research + Document Extraction) in a single agent workflow

---

## 🏆 Summary of learnings

True learning comes from doing, questioning, and reflecting—so let's put your skills to the test.

To maximize the impact of the Component Library:

* **Start with the Base Solution** – Install the core components (Document Extraction, Research, Executive Brief) first, then add specialized components (ServiceNow) as needed
* **Leverage Shared Components** – The Content Synthesizer is the shared engine behind Research and Executive Brief—understanding it helps you optimize both pipelines
* **Use Instructions Effectively** – Your agent's system instructions determine when and how components are invoked; invest time in writing clear, specific instructions
* **Customize Through Parameters** – Use optional inputs (Additional Instructions, Style Controls) to tailor component output without modifying the underlying component
* **Think Modular** – Combine multiple components in a single agent to create sophisticated multi-capability assistants

---

### Conclusions and recommendations

**Component Library golden rules:**

* Always use managed solutions unless you specifically need to modify component internals
* Ensure AI Builder credits are provisioned before importing prompt-based components
* Write clear agent instructions that describe when each component should be invoked
* Test components individually before combining them in complex agent workflows
* Use the Research Component for comprehensive, citation-backed reports and the Executive Brief Generator for stakeholder-ready summaries
* Share the Component Library across your organization—the same solutions can be imported into multiple environments for consistent capabilities

By following these principles, you'll dramatically accelerate agent development by leveraging pre-built, enterprise-grade AI capabilities rather than building from scratch—enabling your team to focus on business logic and user experience.

---
