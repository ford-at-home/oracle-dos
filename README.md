# oracle-dos

## Product Shape: Deep Research Wrapper → Domain-Aware Business Idea Engine

This is actually a strong layered product model. Annoyingly coherent, even. The trick is not to jump straight to “genius business ideas,” because humans adore building the chandelier before pouring the foundation.

The foundation is the **research orchestration layer**.

---

# Level 1: Deep Research API Wrapper

## Goal

Create a simple API that accepts a research prompt, sends it to a paid deep research provider, tracks the job, and returns the result.

## Core capability

User submits:

```json
{
  "prompt": "Research emerging business opportunities in commercial HVAC automation for mid-market facilities.",
  "provider": "openai_deep_research",
  "output_format": "markdown"
}
```

System returns:

```json
{
  "job_id": "dr_123",
  "status": "completed",
  "result": "...research output...",
  "citations": [],
  "metadata": {
    "provider": "openai_deep_research",
    "duration_seconds": 842,
    "cost_estimate": 3.42
  }
}
```

## What Level 1 proves

It proves that you can:

* Submit deep research jobs reliably.
* Track async completion.
* Normalize responses from one or more providers.
* Store results.
* Estimate cost.
* Handle failures, retries, and timeouts.

## Core objects

```ts
ResearchJob {
  id: string
  userId: string
  prompt: string
  provider: string
  status: "queued" | "running" | "completed" | "failed"
  result?: string
  citations?: Citation[]
  costEstimate?: number
  createdAt: string
  completedAt?: string
}
```

## Level 1 product promise

> “Give us a research prompt. We’ll run a deep research job and return the result.”

Simple. Unsexy. Useful. Exactly the kind of thing everyone skips, then cries into their AWS bill.

---

# Level 2: Guided Research Intake

## Goal

Move from raw prompt submission to a structured research intake flow.

Instead of asking users to write a perfect prompt, the app helps them describe what they are researching, why they care, what they already know, and what normal deep research might miss.

## User-facing flow

The user fills out fields like:

```text
Research topic:
What are you trying to understand?

Domain context:
What industry, market, technology, or customer group does this relate to?

User’s current expertise:
What do you already understand well?

Blind spots:
What do you suspect typical research tools might overlook?

Desired output:
What do you want back? Examples: opportunity map, market analysis, technical brief, product ideas, competitor landscape.

Depth:
Quick scan / standard / exhaustive

Risk tolerance:
Conservative / balanced / speculative

Time horizon:
Now / 1-2 years / 3-5 years / 5+ years
```

## Voice dictation support

For every field, the user can either type or dictate.

Flow:

1. User taps microphone.
2. User rambles like a brilliant mammal under deadline pressure.
3. Audio is transcribed.
4. The app cleans it up into structured field input.
5. User can edit before submission.

Example:

```json
{
  "raw_audio_url": "s3://bucket/input.oga",
  "transcript": "I'm interested in insurance claims automation...",
  "structured_fields": {
    "topic": "Insurance claims automation",
    "domain_context": "Property and casualty insurance claims operations",
    "expertise": "Claims engineering, legacy modernization, agentic workflows",
    "blind_spots": "Operational friction inside carrier systems that generic market reports miss"
  }
}
```

## What Level 2 proves

It proves that the system can:

* Turn messy human intent into structured research instructions.
* Preserve domain nuance.
* Generate better prompts than most users would write manually.
* Support voice-first intake.
* Capture “what the generic model might miss.”

## Level 2 product promise

> “Describe what you care about, even messily. We’ll turn it into a high-quality deep research task.”

That is much better than “write a prompt,” which is basically asking users to become unpaid prompt janitors.

---

# Level 3: Interactive Research Orchestration

## Goal

Add dynamic follow-up questions, LLM callbacks, and multi-step research behavior.

This is where the system stops being a thin wrapper and becomes a research agent.

## Core behavior

The system does not simply accept input and run research. It first reasons about whether the user has provided enough context.

Example:

User says:

```text
I’m interested in logistics automation.
```

The system asks:

```text
Are you more interested in warehouse operations, last-mile delivery, freight brokerage, fleet maintenance, supply chain planning, or something else?
```

Then:

```text
Do you have firsthand experience in this area, or are you exploring it from the outside?
```

Then:

```text
Are you looking for SaaS ideas, service businesses, data products, marketplace ideas, or AI workflow tools?
```

## LLM callbacks

The research workflow can call back into an LLM between stages:

```text
Stage 1: Clarify user expertise.
Stage 2: Generate research plan.
Stage 3: Run web/deep research.
Stage 4: Extract opportunity categories.
Stage 5: Ask user which categories they understand deeply.
Stage 6: Run deeper targeted research.
Stage 7: Generate business ideas.
Stage 8: Score ideas against user expertise, market timing, feasibility, and novelty.
```

## Callback examples

```ts
onResearchResult(result) {
  return llm.extractOpportunityCategories(result)
}

onCategorySelection(categories, userProfile) {
  return llm.generateFollowUpQuestions(categories, userProfile)
}

onFinalSynthesis(researchArtifacts, userExpertise) {
  return llm.generateBusinessIdeas(researchArtifacts, userExpertise)
}
```

## Level 3 product promise

> “We don’t just research your topic. We interrogate your expertise, discover overlooked categories, and guide the investigation toward opportunities you are unusually qualified to see.”

That’s the real product.

---

# Final App Concept: Domain-Expert Business Idea Discovery

## High-level user story

A user enters topics they consider themselves **intermediate or better** at.

The app runs research on those topics, extracts meaningful categories, asks the user which areas they know intimately, then performs deeper research to identify business opportunities hiding inside their expertise.

## Example flow

### Step 1: Topic intake

User enters:

```text
Claims modernization
Brazilian jiu jitsu gyms
Civic hackathons
AWS deployment automation
```

Human beings contain multitudes, apparently.

---

### Step 2: Initial research per topic

For each topic, the app runs a broad deep research task:

```text
Research the current landscape, emerging problems, market shifts, underserved customer segments, recent technical changes, and business opportunities in [topic].
```

---

### Step 3: Category extraction

For “claims modernization,” the system might extract:

```text
1. FNOL automation
2. Adjuster workflow optimization
3. Litigation risk prediction
4. Policyholder self-service
5. Claims data normalization
6. Fraud triage
7. Vendor network coordination
8. AI-assisted estimate review
9. Legacy Guidewire modernization
10. Regulatory and compliance reporting
```

---

### Step 4: Expertise calibration

The app asks:

```text
Which of these do you know intimately from direct experience?
```

User selects:

```text
- Claims data normalization
- Legacy modernization
- Adjuster workflow optimization
- AI-assisted delivery workflows
```

---

### Step 5: Targeted double-dive

Now the system runs deeper research only on the overlap between:

```text
Market pain
User expertise
Recent shifts
Underserved niches
Feasible product surfaces
```

Prompt shape:

```text
Research overlooked business opportunities at the intersection of claims data normalization, legacy claims modernization, adjuster workflow optimization, and AI-assisted software delivery.

Prioritize opportunities that would be visible to an experienced claims engineering leader but likely missed by generic market research.

Identify workflow pain, buyer urgency, technical feasibility, existing alternatives, gaps in current products, regulatory/compliance constraints, and possible wedge products.
```

---

### Step 6: Business idea generation

Final output:

```text
Idea 1: Claims PRR Readiness Copilot
Idea 2: Adjuster Workflow Simulation Sandbox
Idea 3: Legacy Claim Model Normalization Toolkit
Idea 4: AI QA Layer for Claim Estimate Reviews
Idea 5: Claims Modernization Integration Map Generator
```

Each idea gets scored.

| Dimension               | Score |
| ----------------------- | ----: |
| Founder-domain fit      |  9/10 |
| Market urgency          |  8/10 |
| Build feasibility       |  7/10 |
| Competitive whitespace  |  6/10 |
| Distribution difficulty |  8/10 |
| MVP clarity             |  9/10 |

---

# Recommended Architecture

## Frontend

Use a simple React app.

Core screens:

1. Topic intake
2. Voice dictation / transcription review
3. Research parameter selection
4. Job progress dashboard
5. Category selection
6. Follow-up questions
7. Final idea report

## Backend

Use an API service that separates:

```text
Research Intake
Prompt Builder
Provider Adapter
Job Orchestrator
Result Store
Category Extractor
Follow-up Question Engine
Idea Synthesizer
Scoring Engine
```

## Suggested service boundaries

```text
/api/research-jobs
/api/transcriptions
/api/research-intake
/api/categories
/api/followups
/api/ideas
/api/reports
```

## Data model

```ts
UserTopic {
  id: string
  userId: string
  title: string
  expertiseLevel: "beginner" | "intermediate" | "advanced" | "expert"
  notes?: string
}

ResearchRun {
  id: string
  userId: string
  topicIds: string[]
  status: string
  researchDepth: string
  goal: string
}

ResearchArtifact {
  id: string
  runId: string
  type: "deep_research" | "web_research" | "category_extraction" | "idea_synthesis"
  content: string
  citations?: Citation[]
}

OpportunityCategory {
  id: string
  runId: string
  topicId: string
  name: string
  description: string
  selectedByUser: boolean
  expertiseSignal?: string
}

BusinessIdea {
  id: string
  runId: string
  title: string
  summary: string
  targetCustomer: string
  painPoint: string
  wedgeProduct: string
  whyNow: string
  founderFit: number
  feasibility: number
  marketUrgency: number
  novelty: number
}
```

---

# The Important Product Insight

The product is **not** “deep research as a service.”

That is Level 1.

The actual product is:

> **A business idea discovery engine that uses deep research to find overlooked opportunities inside a user’s existing domain expertise.**

That distinction matters. Otherwise this becomes yet another shiny wrapper around an expensive API, and history already has enough wrappers. We are drowning in wrappers. Somewhere, a SaaS landing page just generated itself.

---

# MVP Sequence

## MVP 1: Research API wrapper

Build:

* Prompt in
* Deep research provider call
* Async job tracking
* Result storage
* Markdown report output

Do not build category selection yet.

## MVP 2: Structured intake

Add:

* Research parameters
* Voice transcription
* Prompt builder
* User-editable generated prompt
* Better output templates

## MVP 3: Category extraction

Add:

* Extracted categories from research
* User category selection
* Expertise calibration questions

## MVP 4: Double-dive research

Add:

* Follow-up research jobs based on selected categories
* More focused opportunity search
* Research artifact graph

## MVP 5: Business idea engine

Add:

* Idea generation
* Scoring
* Founder-fit analysis
* MVP wedge proposal
* Competitive risk
* Suggested next research task

---

# First Concrete Build Spec

## Build this first

```text
POST /research-jobs
```

Accepts:

```json
{
  "topic": "string",
  "context": "string",
  "goal": "string",
  "blind_spots": "string",
  "output_type": "opportunity_map",
  "depth": "standard"
}
```

Backend generates a provider-ready prompt:

```text
You are conducting deep research on the following topic:

Topic:
{{topic}}

Context:
{{context}}

Research goal:
{{goal}}

Important blind spots:
{{blind_spots}}

Output type:
{{output_type}}

Produce a structured report with:
1. Executive summary
2. Current landscape
3. Emerging shifts
4. Underserved user segments
5. Pain points
6. Opportunity categories
7. Potential business ideas
8. Evidence and citations
9. Open questions for follow-up research
```

Then submit it to the deep research API.

That gives you the first load-bearing brick. Not glamorous, but neither is a sewer system, and civilization seems oddly fond of those.

## Add a “Signal Calibration” Step

This is the missing bridge between **research output** and **actually useful business ideas**.

The app should not just ask:

> “Which categories are you familiar with?”

That is too abstract. People overestimate expertise because the species is adorable and doomed.

Instead, ask:

> “Which of these signals can you personally distinguish bullshit from reality on?”

That’s much sharper.

---

# Updated Flow

## Step 1: User enters topic

Example:

```text
I’m interested in AI tools for insurance claims modernization.
```

---

## Step 2: Broad deep research runs

The system runs the initial research pass and extracts:

* Market categories
* Pain points
* Emerging shifts
* Product gaps
* Buyer behavior
* Technical constraints
* Regulatory or operational blockers

---

## Step 3: Opus-style synthesis pass extracts “signals”

After the raw deep research comes back, a stronger reasoning model analyzes it and says:

```text
I found six signals that may indicate interesting business opportunities in this space.
```

A **signal** is not just a topic. It is a pattern that may reveal opportunity.

Example signals:

```text
1. Claims teams are adopting AI pilots, but lack trustable audit trails.
2. Adjusters are drowning in fragmented vendor communication.
3. Legacy claim systems contain valuable structured data, but teams cannot easily expose it.
4. Compliance teams are becoming a hidden blocker for AI adoption.
5. FNOL automation is common, but downstream orchestration remains brittle.
6. Engineering teams are being asked to modernize claims systems without clear domain abstractions.
```

---

## Step 4: Ask the user the bullshit-detector question

This should be close to verbatim:

```text
I picked out six signals from the research.

Which three of these are areas where you could tell bullshit from reality?

In other words: where do you have enough firsthand experience to know whether this is a real pain, fake trend, vendor fantasy, or overlooked opportunity?
```

That prompt is excellent because it does three things:

1. It flatters expertise without being fake.
2. It filters for lived domain knowledge.
3. It prevents the app from generating generic LinkedIn sludge dressed up as strategy.

---

# Signal Object

Add this to the data model:

```ts
ResearchSignal {
  id: string
  runId: string
  topicId: string
  title: string
  description: string
  evidenceSummary: string
  sourceArtifacts: string[]
  whyItMightMatter: string
  bullshitRealityTest: string
  selectedByUser: boolean
  userConfidence?: "low" | "medium" | "high"
}
```

---

# Example Signal Card

```text
Signal:
Compliance is becoming the real bottleneck for enterprise AI adoption.

What the research suggests:
Teams are not primarily blocked by model quality. They are blocked by explainability, approval workflows, policy evidence, and auditability.

Why it might matter:
The buyer may not be the innovation team. The wedge product may need to serve risk, compliance, platform engineering, or architecture governance.

Bullshit reality test:
Have you seen AI projects slow down because no one could answer approval, audit, or policy-control questions clearly?
```

Then the UI asks:

```text
Can you personally evaluate this signal?

[Strong yes] [Somewhat] [No]
```

Or more bluntly:

```text
Could you tell bullshit from reality here?

[Yes] [Maybe] [No]
```

Better. Less corporate fog machine.

---

# Step 5: User selects strongest signals

The user picks three.

Example:

```text
Selected:
- Compliance is becoming the real bottleneck for enterprise AI adoption.
- Legacy claim systems contain valuable structured data, but teams cannot easily expose it.
- Engineering teams are being asked to modernize claims systems without clear domain abstractions.
```

Now the app has the magic overlap:

```text
researched opportunity space
+
user’s actual domain bullshit detector
+
market/technical signals
```

That is where the good ideas come from.

---

# Step 6: Double-dive only on selected signals

Now the deeper research prompt becomes much better:

```text
Conduct deeper research into the following selected opportunity signals:

1. Compliance is becoming the real bottleneck for enterprise AI adoption.
2. Legacy claim systems contain valuable structured data, but teams cannot easily expose it.
3. Engineering teams are being asked to modernize claims systems without clear domain abstractions.

The user selected these because they believe they can distinguish real pain from vendor hype in these areas.

For each signal:
- Validate whether this is a real market problem.
- Identify who feels the pain most acutely.
- Identify what existing solutions fail to address.
- Look for workflows, budget owners, and adoption blockers.
- Identify possible wedge products.
- Separate durable opportunity from short-lived hype.
```

---

# Step 7: Generate business ideas from selected signals only

Now the idea generator is constrained to areas where the user has judgment.

Output should include:

```text
Business Idea
Source Signal
Target Customer
Pain Point
Why Existing Tools Fail
Why This User Might Have an Edge
MVP Wedge
Evidence Strength
Bullshit Risk
Next Validation Step
```

Example:

```text
Idea:
PRR Readiness Copilot for Enterprise AI Projects

Source signal:
Compliance is becoming the real bottleneck for enterprise AI adoption.

Target customer:
Enterprise platform teams trying to ship AI-enabled internal tools.

Pain point:
Teams can build prototypes faster than they can get approvals.

Why existing tools fail:
Most AI governance tools focus on policies and dashboards, not the messy artifact-generation workflow required to pass internal approval gates.

Why this user might have an edge:
The user has firsthand exposure to engineering delivery, enterprise governance friction, and AI-assisted SDLC workflows.

MVP wedge:
Upload a PRD, architecture summary, or repo description. The system generates likely approval questions, missing evidence, and draft responses mapped to policy controls.

Bullshit risk:
High if buyers already have strong internal governance tooling. Lower if approval workflows remain informal, fragmented, or tribal.

Next validation step:
Interview five engineering leads who recently attempted to ship an AI-enabled internal workflow.
```

---

# Better Name for This Step

Possible names:

| Name                      | Verdict                          |
| ------------------------- | -------------------------------- |
| Signal Calibration        | Best overall                     |
| Bullshit Detector         | Best internal/product flavor     |
| Expertise Calibration     | Clean but boring                 |
| Reality Check             | Friendly                         |
| Domain Signal Selection   | Accurate, sounds like a tax form |
| Founder Edge Mapping      | More startup-y                   |
| Opportunity Signal Triage | Good for serious users           |

I’d use:

## User-facing

```text
Reality Check
```

## Internal system name

```text
Signal Calibration
```

## Fun copy

```text
Which of these can you tell bullshit from reality on?
```

That gives you a clean product surface without sanding off the useful sharp edge.

---

# Updated Product Ladder

## Level 1: Deep Research Wrapper

Prompt in, research out.

## Level 2: Guided Research Intake

Structured parameters, voice dictation, better prompt generation.

## Level 3: Signal Calibration

Research comes back, model extracts signals, user selects the ones where they have real judgment.

## Level 4: Interactive Double-Dive

The system runs deeper research on selected signals and asks dynamic follow-up questions.

## Level 5: Business Idea Engine

The app generates business ideas constrained by:

```text
research evidence
+
selected signals
+
user expertise
+
market gaps
+
feasibility
```

This is the shape. The signal step is the difference between “AI generated ideas” and “ideas that might actually survive first contact with reality,” which, historically, has been rough for both startups and PowerPoint.

