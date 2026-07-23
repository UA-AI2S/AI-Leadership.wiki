<p><img src="https://images.unsplash.com/photo-1674027444485-cec3da58eef4?q=80&w=1932&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=1000>

**Image credit:** [Growtika](https://unsplash.com/@growtika). Unsplash.com.

***

This library contains 30+ ready-to-use prompt templates organized by leadership task. Copy these prompts, personalize the bracketed fields, and save to your own library. Each prompt specifies the recommended tool, though most work across all platforms.

Conventions:  [BRACKETS] = Replace with your specific information.  ★ = Facilitator recommended for demo.

### CATEGORY 1 — Email & Professional Correspondence


📝  ★  1.1  A university Dean needs to send a message to faculty about a new AI policy following a leadership council decision.   ▶  Microsoft Copilot

Step 1 — Open a new email in Outlook, click the Copilot icon ("Draft with Copilot")

Step 2 — Enter this prompt:
```
Draft a professional email to all college faculty announcing that the 
University has adopted a formal Generative AI Academic Integrity Policy 
effective Fall 2026. Tone should be collegial and forward-looking, not 
punitive. Include: (1) rationale for the policy, (2) three key faculty 
obligations under the policy, (3) a call to action to attend a 
mandatory training session on August 14, 2026, and (4) a link 
placeholder for the full policy document. Keep it under 300 words.
```
Refinement prompts you can issue inline:

* "Make the tone more urgent without being alarmist."
* "Shorten the obligations section to one sentence each."
* "Add a sentence acknowledging faculty concerns about workload."

📝  ★  1.2  Empathetic Response to Faculty Concern   ▶  Claude · Microsoft Copilot · Gemini
--
```
Act as my chief of staff. I am a [Dean/VP/Director] at the University of 
Arizona. A faculty member named [DESCRIBE ROLE, NOT NAME] has written to 
me expressing frustration about [BRIEFLY DESCRIBE ISSUE — budget, 
workload, policy, tenure process]. The email tone is [upset / 
accusatory / disappointed].  

Draft a response that: (1) Acknowledges their concern without 
defensiveness, (2) Explains the institutional context in 1 sentence, (3) 
Commits to a specific next step with a timeline, (4) Closes warmly.  

Tone: Empathetic, professional, direct. Length: 3 paragraphs maximum.
```

> 💡 **Tip:** After reading the draft, ask: 'Make the second paragraph more specific about [timeline/process/contact]. Remove any passive voice.'

📝  1.3  Donor Acknowledgment Letter   ▶  Microsoft Copilot · Claude
--
```
I am a [role] at the University of Arizona. A donor has contributed [GIFT 
SIZE — do not use specific amounts if you plan to use a consumer AI tool] 
to [COLLEGE/PROGRAM/FUND]. This is their [first/third/tenth] gift. The 
program they supported focuses on [BRIEF DESCRIPTION]. 

Write a personal, warm acknowledgment letter from me that: (1) Opens with 
a specific detail about the impact of the program they supported, (2) 
Connects their gift to the university's strategic mission, (3) Notes that 
we will follow up with [specific next step], (4) Closes with an 
invitation to [event/campus visit/call].  

Tone: Warm, genuine, not transactional. Length: 1 page maximum.
```

> 💡 **Tip:** For major donors, paste in a brief, anonymized description of their interests — AI will personalize the letter significantly.



📝  1.4  Campus-Wide Policy Announcement (Plain Language)   ▶  Gemini · Claude
--
```
I need to communicate a new policy to all [faculty / staff / students / 
the campus community] at a large research university. The policy is: 
[DESCRIBE POLICY IN 2-3 SENTENCES]. The policy takes effect [DATE]. The 
reason for the policy is [BRIEF RATIONALE].

Write a campus announcement that: (1) States the change clearly in the 
first sentence, (2) Explains the 'why' in plain language (no jargon, 
8th-grade reading level), (3) Tells recipients what they need to DO and 
by when, (4) Provides a contact for questions.

Format: Short paragraphs, one key-action call-out box. Subject line included.
```
> 💡  **Tip:** Ask AI to check readability: 'Rate this announcement on a Flesch-Kincaid scale and simplify any sentence over 20 words.'



📝  1.5  Declining a Request Professionally   ▶  Claude · Microsoft Copilot
--
```
I am a [ROLE] at the University of Arizona. I need to decline a request 
from [DESCRIBE REQUESTER — colleague, external partner, vendor, community 
organization] who asked for [DESCRIBE REQUEST]. The reason I am declining 
is [REAL REASON — can be simplified].  

Draft a response that: (1) Expresses appreciation for the request, (2) 
Clearly declines without over-explaining or apologizing excessively, (3) 
Offers a specific alternative or resource where possible, (4) Leaves the 
relationship intact. 

Tone: Decisive but collegial. Length: 2 paragraphs.
```

> 💡 **Tip:** The hardest part of a decline email is the opening. Ask AI: 'Rewrite the first sentence so it does not begin with I, We, or Unfortunately.'


📝  1.6  Multilingual Communication (Spanish)   ▶  Google Gemini · Claude
--
```
Translate the following institutional communication into professional, 
formal Mexican Spanish, appropriate for a diverse university community. 
Preserve all formatting and do not translate proper nouns (University of 
Arizona, [program name]).

Original text: [PASTE YOUR ENGLISH TEXT HERE]

After translating, briefly note any culturally nuanced adjustments you made and why.
```

> 💡 **Tip:** Gemini has the strongest multilingual performance. For Portuguese, Mandarin, or other languages the Tucson community speaks, the same prompt structure applies.

### CATEGORY 2 — Meeting Management & Agendas

📝  ★  2.1  Strategic Meeting Agenda with Pre-Read   ▶  Microsoft Copilot · Gemini
--
```
I am chairing a [LENGTH]-minute [MEETING NAME — e.g., Dean's Council / Cabinet / Academic Senate Committee] with [NUMBER] attendees from [DESCRIBE UNITS]. The meeting date is [DATE].

The agenda items are:
• [ITEM 1 — e.g., Q3 Enrollment Update]
• [ITEM 2 — e.g., New Faculty Hiring Strategy]
• [ITEM 3 — e.g., Budget Variance Discussion]
• [ITEM 4 — e.g., Decision: New Certificate Program Approval]

Create a structured agenda with: 
(1) Time allocations for each item, 
(2) A 1-sentence purpose statement for each item (Inform / Discuss / Decide), 
(3) 2–3 pre-read reflection questions for the decision item, 
(4) A clear owner for each agenda item.
```

> **💡 Tip:** After generating, ask: 'Identify which items could be moved to async communication before the meeting to save time for the decision item.'

📝  2.2  Meeting Minutes Summary   ▶  Microsoft Copilot (M365) · Claude
--
```
Below are raw notes from a [MEETING TYPE] I chaired on [DATE]. Attendees included [LIST ROLES — not names if this is sensitive]. Please transform these notes into professional meeting minutes with: (1) Meeting header (date, attendees by role, facilitator), (2) Key decisions made (highlighted), (3) Action items in a table with Owner, Task, and Due Date columns, (4) Items tabled for next meeting.

Raw notes: [PASTE YOUR NOTES — anonymize attendees if using a consumer tool]
```
> **💡 Tip:** M365 Copilot in Teams can do this automatically from a meeting transcript. If using Teams meetings, explore the built-in meeting recap feature before doing it manually.

📝  2.3  One-on-One Meeting Preparation   ▶  Claude · Gemini
--
```
I have a [LENGTH] one-on-one meeting with my [direct report / supervisor / peer] who oversees [THEIR DOMAIN] at the University of Arizona. The context is [BRIEF CONTEXT — routine check-in / performance concern / planning discussion].

Generate: (1) 5 thoughtful check-in questions to open the meeting, (2) 3 strategic topics I should raise based on this context, (3) 2 questions to close the meeting and confirm alignment.

Tone: Collegial, curious, not interrogative.
```
> **💡 Tip:** Provide more context for better questions. You can paste your last email exchange (anonymized) and ask AI to identify themes worth addressing.

### CATEGORY 3 — Strategic Planning & Decision Support

📝  ★  3.1  Executive Decision Memo   ▶  Anthropic Claude
--
```
Act as a senior policy analyst at a major research university. I am a [ROLE] preparing a decision memo for [AUDIENCE — Provost / Board / Cabinet]. The decision is: [STATE DECISION CLEARLY]. Background: [2–3 sentence context].

Write a structured 1–2 page decision memo with these sections:
• SITUATION: What conditions make this decision necessary now?
• OPTIONS: Present 3 realistic options (including 'do nothing')
• RECOMMENDATION: State your recommended option and primary rationale
• RISKS: 3 implementation risks and proposed mitigations
• NEXT STEPS: 3 concrete actions, each with an owner and timeline

Tone: Confident, evidence-based, concise.
```

> **💡 Tip:** Claude excels at structured document production. After the first draft, ask: 'Sharpen the Recommendation section — make it more direct and remove any hedging language.'

📝  3.2  SWOT Analysis for a University Initiative   ▶  Claude · Gemini
--
```
I am a [ROLE] at the University of Arizona evaluating [INITIATIVE — new program, partnership, policy change, budget reallocation]. Help me build a SWOT analysis from the perspective of a university executive.

For each quadrant (Strengths, Weaknesses, Opportunities, Threats), provide 4 substantive, specific items — not generic placeholders. Frame Opportunities and Threats in terms of the higher education landscape (enrollment trends, state funding, peer competition, accreditation, federal policy).

After the SWOT, add a 'Strategic Implication' paragraph: what does this SWOT suggest about whether to proceed?
```

> **💡 Tip:** Follow up with: 'Now identify the single most critical threat we should address first if we proceed, and suggest a mitigation strategy.'

📝  3.3  Scenario Planning — Three Futures   ▶  Anthropic Claude · Gemini
--
```
I need to prepare for three possible futures around [STRATEGIC ISSUE — enrollment decline, state budget cut, AI disruption, federal funding loss]. Help me build three planning scenarios:

• OPTIMISTIC: What does the best realistic outcome look like in 3 years?
• BASELINE: What is the most likely trajectory if we maintain current strategy?
• ADVERSE: What does a significant negative outcome look like and what triggers it?

For each scenario, describe: (1) Key characteristics, (2) Indicators we would see in Year 1, (3) Strategic responses we should prepare now.

Format as a comparison table.
```

> **💡 Tip:** Scenario planning is where Claude's reasoning depth shines. Provide as much institutional context as is publicly appropriate — it significantly improves output quality.

📝  3.4  Strategic Priorities Communication to Unit   ▶  Claude · Microsoft Copilot
--
```
I am a [ROLE] at the University of Arizona. I need to communicate our unit's top 3 priorities for [ACADEMIC YEAR] to my team of [NUMBER] [faculty/staff/administrators]. The priorities are: (1) [PRIORITY 1], (2) [PRIORITY 2], (3) [PRIORITY 3].

Write a compelling, authentic message from me that: (1) Connects these priorities to the broader U of A mission and strategic plan, (2) Explains WHY these specific priorities, not just what they are, (3) Describes what success looks like at year-end, (4) Invites collaboration and acknowledges challenges ahead.

Tone: Inspirational but honest. Not corporate. Length: 4–5 paragraphs.
```

> **💡 Tip:** After drafting, paste in 2–3 sentences from something you actually wrote recently and ask: 'Revise the draft to match the voice and rhythm of this writing sample.'



### CATEGORY 4 — Document Analysis & Research Synthesis

📝  ★  4.1  NotebookLM Multi-Document Briefing   ▶  Google NotebookLM
--
```
IN NOTEBOOKLM — Upload your documents first, then ask:

I have uploaded [NUMBER] documents related to [TOPIC]. Please provide:
1. A 200-word executive summary that captures the most important finding or conclusion across ALL documents.
2. The 3 most significant points of AGREEMENT across the sources.
3. The 3 most significant points of TENSION or DISAGREEMENT.
4. The single most important implication for a university leader making decisions about [TOPIC].

Cite specific documents and page locations for every claim.
```

> **💡 Tip:** The citation requirement is critical — it forces NotebookLM to ground every statement in your actual documents, eliminating hallucination risk.

📝  4.2  Policy Brief Summary (Any Long Document)   ▶  NotebookLM · Claude · Gemini
--
```
I am uploading a [LENGTH]-page [DOCUMENT TYPE — report, policy, audit, accreditation review] related to [TOPIC]. I need to read it for a meeting in 30 minutes.

Please provide:
• WHAT IT IS: 1 sentence describing the document's purpose and source
• BOTTOM LINE UP FRONT: The 2–3 most important conclusions or recommendations
• KEY DATA POINTS: The 5 most compelling statistics or findings
• WHAT I NEED TO RESPOND TO: Any sections that require my decision, approval, or comment
• OPEN QUESTIONS: What does this document NOT answer that I will likely be asked about?

[PASTE DOCUMENT TEXT or upload to NotebookLM]
```

> 💡 Tip: For PDFs over 50 pages, NotebookLM is the superior tool — it handles large documents without degradation in analysis quality.

📝  4.3  Comparative Analysis of Peer Institution Practices   ▶  Anthropic Claude · Gemini
--
```
I am researching how peer institutions handle [TOPIC — AI governance, online program expansion, faculty workload policy, graduate funding models]. Based on your training knowledge [or: based on these articles I will paste], provide a structured comparison:

• List 4–5 specific approaches used at peer R1 universities (name institutions where possible)
• For each: what is their approach, what evidence suggests it works, what are the known drawbacks?
• What approaches are most relevant to a university with U of A's profile (large public land-grant, R1, diverse student body, significant research enterprise)?
• Identify 1–2 practices that appear underexplored in the sector that U of A could pioneer.

```

> **💡 Tip:** Claude has strong training data on higher education policy. Follow up with: 'What questions should I be asking that I haven't considered yet?'



### CATEGORY 5 — Budget, Resource & Administrative Narratives

📝  5.1  Budget Request Narrative   ▶  Claude · Microsoft Copilot
--
```
I am preparing a budget request for [RESOURCE — FTE hire, equipment, program funding, space] at the University of Arizona. The request amount is [RANGE — e.g., 'mid six figures' for consumer tools, specific for institutional tools]. The strategic rationale is: [2–3 sentence explanation].

Write a compelling 1-page budget narrative that: (1) Opens with the problem this resource solves (student impact, institutional risk, competitive gap), (2) Explains why this investment now and not later, (3) Describes the expected ROI or impact in measurable terms, (4) Addresses the most likely objection (cost), (5) Closes with a specific ask and implementation timeline.

Audience: A Provost or CFO who sees 40 such requests per cycle.
```

> **💡 Tip:** The strongest budget narratives open with student or mission impact, not with cost. Ask AI to 'rewrite the opening to lead with the problem, not the solution.'

📝  5.2  Annual Report Narrative Section   ▶  Claude · Microsoft Copilot
--
```
 need to write the narrative section for our [UNIT/COLLEGE/DIVISION] annual report covering [ACADEMIC YEAR]. Key accomplishments include: [LIST 5–8 BULLET POINTS OF ACTUAL ACHIEVEMENTS]. Challenges we navigated: [LIST 2–3]. Looking ahead, our focus is: [LIST 2–3 PRIORITIES].

Write a 600-word narrative that: (1) Weaves the accomplishments into a coherent story of progress (not a list), (2) Acknowledges challenges with honesty but maintains forward momentum, (3) Ends with a compelling vision for the coming year that inspires confidence in leadership.

Tone: Proud but not self-congratulatory. Forward-looking. Data-informed.
```

> 


### CATEGORY 6 — Personnel & Human Resources Communications

📝  6.1  Letter of Recommendation Framework   ▶  Claude · Microsoft Copilot
--
```
⚠️ DATA NOTE: Do not include the candidate's actual name or identifying details in a consumer AI tool. Use role descriptors instead.

I need to write a letter of recommendation for a [FACULTY RANK/STAFF TITLE] who is applying for [POSITION — promotion, external award, fellowship, new position]. Their most notable contributions are: [LIST 3–4 SPECIFIC ACCOMPLISHMENTS — using general descriptors].

Write a strong letter of recommendation that: (1) Opens with a clear, memorable statement of my recommendation, (2) Uses 2 specific stories or examples (placeholder — I will fill in real examples), (3) Addresses the specific qualities needed for [TARGET ROLE/AWARD], (4) Closes with an unconditional, enthusiastic endorsement.

After drafting, flag any language that sounds generic or that I should replace with a real example.
```
> **💡 Tip:** Always insert real, specific examples in place of placeholders before sending. AI-generated letters that lack specificity are recognizable and undermine the candidate.

📝  6.2  Performance Feedback Framework (Constructive)   ▶  Claude
--
```
⚠️ DATA NOTE: Do not include employee names. Use role descriptors.

I need to provide written performance feedback to a [ROLE] who has shown strong performance in [AREA] but has a persistent challenge in [AREA — communication, meeting deadlines, stakeholder management].

Help me draft feedback that: (1) Opens with genuine recognition of strengths (specific behavior, not trait), (2) Describes the challenge using observable behavior, not personality attribution, (3) Explains the organizational impact of the challenge, (4) Co-creates a path forward (offers support, not just expectation), (5) Closes with confidence in the person's ability to grow.

This is for a formal performance review document.
```

> **💡 Tip:** This is one of the highest-value uses of AI for managers. The SBI framework (Situation-Behavior-Impact) is well-represented in Claude's training — you can ask it to format the feedback using SBI explicitly.



### CATEGORY 7 — Crisis & Sensitive Communications

📝  7.1  Holding Statement (Crisis First Response)   ▶  Claude · Microsoft Copilot
--
```
A [INCIDENT TYPE — serious incident, misconduct allegation, campus disruption, public controversy] has occurred at the University of Arizona. I need to issue a brief holding statement within the next hour while we gather full information.

Write a 3–4 sentence holding statement that: (1) Acknowledges the incident without confirming unverified details, (2) Expresses appropriate concern for affected parties, (3) Commits to sharing more information by [TIMEFRAME], (4) Provides a contact for urgent inquiries.

Tone: Measured, responsible, human. NOT defensive, not corporate-speak. This will be reviewed by Legal and Communications before release.

Note: I will add all specific facts myself after legal review. Draft with [BRACKETS] where specific details go.
```
> **💡 Tip:** CRITICAL: All crisis communications MUST be reviewed by U of A Communications and Legal before release. AI drafts are starting points, never final versions, for sensitive matters.

📝  7.2  Community Update After a Difficult Event   ▶  Claude
--
```
Following [DESCRIBE EVENT TYPE — general, not specific identifying details], I need to communicate with the [CAMPUS / COLLEGE / UNIT] community. The event is [BRIEF GENERAL DESCRIPTION]. The community is feeling [DESCRIBE EMOTIONAL STATE — anxious, grieving, angry, uncertain].

Write a communication that: (1) Leads with acknowledgment of the human impact before any logistics or policy, (2) Provides clear, factual information about what we know and what we do not yet know, (3) Describes the support resources available and how to access them, (4) Affirms community values and our collective commitment to each other, (5) Sets expectations for the next communication.

Avoid: euphemism, over-formality, passive voice, and anything that sounds like it was written by a committee.

```

> **💡 Tip:** Claude is particularly strong at empathetic institutional voice. After the draft, ask: 'Does any sentence sound like it is prioritizing institutional protection over human care? If yes, rewrite it.'






***

Created: 07/14/2026 (C. Lizárraga) <br>
Updated: 07/21/2026 (C.  Lizárraga)
