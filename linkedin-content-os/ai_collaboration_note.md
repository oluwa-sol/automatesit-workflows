# AI Collaboration Note
### How AI Was Used to Build This System

---

This note documents how I used AI during the build process itself, not just in the output the system produces.

---

## Where AI Was Used

**System prompt design**
I used Claude to iterate on the three mode-specific system prompts. My first drafts produced posts that were technically correct but read like templates. I ran each prompt against five test topics, compared outputs, and asked Claude to identify what was making them feel generic. The answer in each case was the same: the prompt was telling the model what to write rather than who was writing it. Reframing the prompts around Damilola's voice, domain, and audience produced measurably different output. The final prompts went through four iterations each.

**Scoring rubric calibration**
The four scoring dimensions (hook strength, clarity, CTA, read time) started as a six-dimension rubric. I asked Claude to evaluate ten LinkedIn posts I considered strong against the original rubric and flag any dimensions that correlated too closely or added noise without signal. Two dimensions were redundant. The final rubric is tighter and produces more actionable feedback because of that pruning.

**Debugging Code nodes**
When the binary data issue appeared, uploaded images weren't passing through the pipeline, I used Claude to diagnose the root cause. The diagnosis identified that n8n passes binary data through HTTP Request nodes but drops it through Code nodes unless explicitly re-attached. That isn't documented clearly in n8n's docs. The fix, pulling binary from the Form Trigger node directly using `$('Form Trigger').first().binary`, came from that conversation.

**Error pattern recognition**
During the BFL API timeout investigation, I used Claude to interpret the ETIMEDOUT error and distinguish between a key issue and a network routing issue. The test confirmed the network path was blocked, not the credentials. That saved time that would have been spent debugging a working API key.

---

## Where AI Was Not Used

**Architecture decisions**, the three-mode structure, the decision to use a separate scoring model, the email delivery approach, and the choice to gate on a score threshold were all made before any code was written. These are product decisions, not generation tasks.

**Judgment calls on output quality**, every test output was evaluated by me, not by a rubric alone. The rubric flags, I decide. Posts that scored 19/20 were still read and edited before being considered final.

**The assessment framing**, the problem statement, the before and after metrics, and the design rationale in the case study reflect my actual experience and commercial practice. They were not generated.

---

## Reflection

The most useful thing AI did in this build was accelerate the iteration loop on prompts and diagnose non-obvious bugs. The least useful thing it would have done is generate the architecture, because that requires knowing what the user actually needs, which requires listening, not generating.

The system I built is designed around the same principle. AI handles the repeatable drafting work, the engineer handles the decisions about what good looks like.
