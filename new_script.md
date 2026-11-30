# Team 102 · Monolith — Final Presentation Speaking Script
**Project:** Beyond the Prompt: How AI Augmentation Is Reshaping Analytical Thinking in Tech and Research  
**Format:** 5 continuous speaker turns · 4 spoken handoffs · ~9–10 minutes total (including 20s opening clip)  
**Aligned to:** [final_ppt_doc.md](final_ppt_doc.md) / [final_ppt_rough.pdf](final_ppt_rough.pdf) (14 Slides)

---

## Delivery Notes
- Display the five team names at the opening (`Slide 1`–`Slide 2`) and use the exact presenter line for each video tile.
- Each speaker takes **one continuous turn**; advance slides at the `[Slide X]` markers.
- Read the **bold handoffs** aloud to cue the next speaker.
- Aim for a natural, conversational pace (~130 words/min, ~9–10 minutes total including the 20-second clip).

---

## Turn 1 · Krishna Jeena (`24F2005894`)
**Covers:** `Slide 1 (Cover)` · `Slide 2 (Team)` · `Slide 3 (Central Question & Goals)` · `Slide 5 (Case 1: Academic Research)`

**[Slide 1 — Cover & Opening Hook]**  
When AI gives you a convincing answer, what would you need to see before you put your name on it?

*(Opening media · CBS 60 Minutes: Cue the passage where Bard is asked about inflation. Start as the five book recommendations are introduced and stop when the reporter reveals the result of checking them — allow ~20 seconds. If playback is unavailable, say: "A CBS reporter checked five books an AI suggested on inflation. Every title was invented.")*

Five books, and every title looked plausible. The reporters only discovered the problem when they tried to find the books. That decision to look outside the answer is where our project begins.

**[Slide 2 — Team 102 · Monolith]**  
We’re Team 102, Monolith—Krishna, Vansh, Disha, Siddhartha, and Yash. Our team spans full-time industry and doctoral practitioners at IBM and IIT Kanpur alongside undergraduate students, giving us a view from both sides of the hiring and review table.

**[Slide 3 — Central Research Question & WEF 2030 Rationale]**  
With the World Economic Forum’s 2025 report ranking analytical thinking as the number-one core skill to 2030 even as AI & big data surges, we asked a three-part question: as AI takes over routine coding and data work, how is analytical thinking changing, what do seniors expect from early-career engineers, and when do practitioners trust AI-assisted work?

**[Slide 5 — Case 1: Academic Research (IIT Kanpur)]**  
*(Note: Methodology on Slide 4 is introduced next by Vansh before his case.)*  
My interview was with a doctoral researcher at IIT Kanpur. He used AI to scout papers, interpret results, and prepare plots. In one project, AI suggested which cavity design would work best in a combustor. That gave him something to investigate—not a final answer. To decide whether the suggestion held up, he went back to primary research papers and tested the claim with computational fluid dynamics simulations. As he put it, *"You always have to read the research paper."*

He also raised a harder question for students: if you skip basic reasoning every time a tool supplies an answer, how will you recognise an impossible result? In his field, you need enough physics and maths to judge whether a simulation or experiment actually supports the claim, because, in his words, whatever result he gets *"has to be 100% correct."*

**Handoff · Vansh, how did we structure the five interviews, and what did checking an answer look like when the evidence came from a business requirement?**

---

## Turn 2 · Vansh Rathee (`23F2004420`)
**Covers:** `Slide 4 (Methodology)` · `Slide 6 (Case 2: Banking Data Engineering)`

**[Slide 4 — Methodology & Analytical Design]**  
Thanks, Krishna. Between 10 and 16 November, each of us recorded one virtual interview with consent—four industry practitioners and one academic researcher, ranging from five months to over seventeen years of experience. We coded the transcripts against six shared themes and four analytical lenses: problem framing, verification and trust, early-career expectations, and ongoing skill development.

The secondary research explains why this matters. Lee and colleagues at CHI 2025 found that higher confidence in generative AI correlates with lower critical-thinking effort. And in Stack Overflow’s 2025 survey of over 33,000 developers, 46 percent distrusted AI accuracy compared to 33 percent who trusted it. We wanted to see what practitioners actually check when an AI draft lands on their desk.

**[Slide 6 — Case 2: Banking Data Engineering (HSBC)]**  
The banking data engineer I interviewed starts with a new requirement. Before touching a pipeline, she traces which existing transformations and downstream services a change will affect. She estimated that AI helped bring that preliminary impact analysis down from one or two days to several hours.

But faster groundwork does not remove the final check. Even when generated code executes cleanly, she still checks whether the output data satisfies the business rule. As she told me, *"no matter if that code is executed successfully, but still you have to do some basic validation."* For students, that distinction is critical: showing that a program ran is easy; explaining what result you expected and why takes real understanding.

**Handoff · Disha, what did your interviewee ask a junior to explain?**

---

## Turn 3 · Disha Raghuwanshi (`22F3003001`)
**Covers:** `Slide 7 (Case 3: Early-Career Data Engineering)`

**[Slide 7 — Case 3: Early-Career Data Engineering (IBM)]**  
My participant, an early-career data engineer at IBM, used AI to unpack unfamiliar code and draft SQL. When I asked how she used it, I first got a general description—so I probed for what she actually checks in a generated query. She named the tables, the joins, and the filters, then ran the query and compared the returned rows against the requirement.

Take a join as an example. The query returns rows—but can the person who wrote it explain which records should appear, which should be left out, and what happens when a record has no match? That is how a reviewer sees whether you understood the requirement.

She put the point plainly: *"If someone can only show the final output but cannot explain it, then it would be concerning."* She also noted that a discrepancy might sit in the data or the requirement rather than the code. A junior who can locate that mismatch and fix it shows something a screenshot of a successful run never can.

**Handoff · Yash, how does an architect apply that kind of review to a whole system—and what patterns emerged across all five interviews?**

---

## Turn 4 · Yash Bhavin Shah (`24F3001676`)
**Covers:** `Slide 8 (Case 4: Enterprise Architecture)` · `Slide 10 (Synthesis Table)` · `Slide 11 (Convergence & Divergence)`

**[Slide 8 — Case 4: Enterprise Architecture (TCS)]**  
The technology architect I interviewed described a shift from *"writing a code"* to *"writing a solution."* His starting point for reviewing an AI draft was to *"read the code, understand the code, map it against the requirement."*

He illustrated this with a data pipeline. It handles one file cleanly in a demo. Tomorrow, the same file arrives twice. Should the system ignore the duplicate, update an existing record, or process it again? Only the business requirement tells you which behaviour is right—and database outages or reruns raise the same test. That is why he says you should not stop at the first output: if two students show similar prototypes, he probes their SQL and design choices to see whose understanding actually holds up.

**[Slide 10 — Cross-Interview Synthesis: Five Analytical Constructs]**  
Zooming out across all five interviews, five recurring constructs emerged: **systems thinking** in owning the full solution, **human-in-the-loop judgment** beyond clean execution, **metacognitive monitoring** through explaining logic, **context-aware verification** against real system specs, and **epistemic vigilance** in research.

**[Slide 11 — Industry vs. Research: Convergence & Divergence]**  
Industry and research simply verify in different places—industry checks business rules, rows, reruns, and system specs, while research checks primary papers, CFD, and experiments. Yet all five accounts converge on one point: understanding and verification remain strictly human duties, echoing Lee et al.’s warning about unchecked AI trust. Where they diverge is the tension between speed and depth: banking data engineering gains hours on groundwork, while academic research warns that early reliance risks skipping foundational reasoning.

**Handoff · Siddhartha, your interview gives us a concrete case of a tool assuming the wrong thing—how does that feed into our model and student roadmap?**

---

## Turn 5 · Sri Siva Siddhartha Varma Chittari (`24F1002705`)
**Covers:** `Slide 9 (Case 5: Cloud Systems)` · `Slide 12 (Influence Model)` · `Slide 13 (Recommendations)` · `Slide 14 (Conclusion & Closure)`

**[Slide 9 — Case 5: Cloud Systems Engineering (IBM)]**  
The early-career cloud systems engineer I interviewed was building a capstone when AI generated code assuming the project used Prisma. As he put it, *"I don't know where it got that I'm using Prisma."* Because he had defined the architecture and data flow first, checking the actual project specification exposed the mismatch immediately, and edge-case testing caught the remaining logic flaws.

**[Slide 12 — Influence & Application Model]**  
That brings us to our influence model. Look at the centre: **human-in-the-loop judgment** decides whether to accept, refine, or reject an AI draft. On the green path, problem framing and strong fundamentals strengthen that judgment, anchored by external corporate or research criteria. On the red path, bypassing judgment lets fabricated assumptions—like Prisma—slip into finished work. And the dashed arrow at the top is the learning loop: every caught assumption becomes a check you reuse next time.

**[Slide 13 — Recommendations: Student Preparation Roadmap]**  
To build that loop before your first role, we recommend three habits across four steps:
1. **Before the prompt:** Practise one core skill without AI each week, and write requirements and acceptance criteria before prompting.
2. **During verification:** Keep a verification log of expected results, edge cases, and assumptions you challenged.
3. **In review:** Prepare a five-minute walkthrough of your data flow, one design trade-off, and how you would diagnose an unfamiliar error.

**[Slide 14 — Conclusion & Answer to Our Central Question]**  
Returning to our opening question—analytical thinking now means framing requirements and tracing consequences; early-career engineers are expected to explain and correct AI-assisted work; and trust comes only from external verification, not a clean run. Five book titles looked convincing until someone checked them. Before you put your name on a result, be ready to show what you checked, what you found, and why you stand by it. Thank you.
