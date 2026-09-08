# Case Study: LinkedIn Content OS
### MUST Company Quest Submission, Damilola Akinbobola

---

## The Problem

My LinkedIn content workflow had one consistent bottleneck. The time between having an idea and having a post ready to publish was 45 to 60 minutes, every single time.

The process looked like this:
- Voice note or rough idea sitting in my head
- Open a blank document, stare at it
- Research the topic manually if it came from something I read
- Write a draft, rewrite the hook three times
- Second-guess the CTA, adjust the length
- Decide it's good enough, post it

The output was inconsistent. Some posts performed well. Others felt flat the moment I published them. I had no systematic way to tell the difference before posting. I was relying entirely on gut feel, and gut feel at the end of a long day is unreliable.

The bottleneck wasn't writing skill. It was the absence of a repeatable, structured process that could produce consistently high-quality output without requiring me to start from scratch every time.

Baseline: 45 to 60 minutes per post, inconsistent output quality, no pre-publish quality signal.

---

## The Solution: LinkedIn Content OS

A three-mode n8n workflow that takes a topic or URL as input and returns a scored, email-delivered LinkedIn post draft in under two minutes.

### How It Works

The system accepts input through a public form with five fields:

1. **Mode**, Planned, New Build, or Discovery
2. **Topic or URL**, the subject or source material
3. **Notes**, optional angle, tone, or specific points to include
4. **Generate image?**, toggle for AI image generation
5. **Upload image**, optional file for pre-existing images

The mode determines the system prompt and framing strategy:

- **Planned**, topic-driven post with a scroll-stopping hook and a closing question
- **New Build**, announcement framing, problem-first, before and after structure
- **Discovery**, builds on a source URL, credits it naturally, adds an original angle

After drafting, a second Claude call scores the post on four dimensions, 1 to 5 each:
- Hook strength
- Clarity
- CTA quality
- Read time efficiency

Total out of 20. Posts scoring 14 or above are delivered to the inbox ready to copy and post. Posts below 14 trigger a separate alert email that flags the specific improvement needed.

Image handling follows this logic:
- Toggle Yes, no upload: DALL-E 3 generates an image
- Toggle Yes, image uploaded: uploaded image is used
- Toggle No, image uploaded: uploaded image noted in email
- Toggle No, no upload: text-only output

The final output arrives by email with the post text, score breakdown, improvement note, and image if generated.

---

## Results

| Metric | Before | After |
|---|---|---|
| Time per post | 45 to 60 minutes | Under 2 minutes |
| Quality consistency | Gut feel | 4-dimension scored rubric |
| Pre-publish quality signal | None | Score out of 20 with specific notes |
| Process to publish | Manual, start from scratch | Fill form, copy from email |

Time saved per post: 43 to 58 minutes.

Across 3 posts per week, that is 2.5 to 3 hours of creative work reclaimed weekly, time that previously went to staring at blank documents and second-guessing drafts.

The quality signal is the less obvious win. A 19/20 post with a specific improvement note like "move the number to line 1 for maximum scroll-stop" makes editing fast and deliberate rather than vague and iterative. The system doesn't replace judgment, it makes the judgment call explicit.

---

## System Architecture

```
Form Trigger (public URL)
    |
Mode Router (Switch)
    |
    ├── Planned → Prepare Planned Prompt
    ├── New Build → Prepare New Build Prompt
    └── Discovery → Fetch URL → Prepare Discovery Prompt
                          |
                    Claude Draft (claude-sonnet-5)
                          |
                    Extract Draft
                          |
                    Claude Score (claude-haiku-4-5)
                          |
                    Parse Score
                          |
                    Score Check (IF >= 14)
                          |
              ┌───────────┴───────────┐
           PASS                    FAIL
              |                       |
        Image Router          Low Score Alert
              |                       |
        Image Check          Send Email (Revision)
              |
    ┌─────────┴──────────┐
 Generate              Skip
    |                   |
 DALL-E 3         Final Output
    |                   |
    └────────┬──────────┘
             |
      Prepare Email Body
             |
      Send Email (Ready)
```

Stack: n8n (self-hosted), Claude Sonnet 5 (drafting), Claude Haiku 4.5 (scoring), DALL-E 3 (image generation), Gmail (delivery)

---

## Design Decisions

**Why two Claude calls instead of one:** Combining drafting and scoring into a single prompt produced worse scores. The model anchored on its own output and rated it generously. Separating the calls, and using a different model for scoring, produced sharper, more critical feedback.

**Why a score threshold:** Without a gate, every draft reaches the user regardless of quality. The 14/20 threshold ensures the system only delivers posts that are genuinely ready. The low-score path isn't a failure, it's the system doing its job.

**Why email delivery:** The form URL is publicly accessible. The non-technical user fills the form, closes the tab, and the result arrives in their inbox. No n8n access required at any point after setup.

**Why three modes:** A single prompt can't serve a build announcement and a discovery post equally well. Framing strategy differs. Build posts lead with the problem, discovery posts engage with a source, planned posts need the strongest possible hook. Separate prompts produce consistently better output for each use case.

---

## Limitations and Next Steps

- LinkedIn posting is manual, copy from email and paste into LinkedIn. LinkedIn's API requires app approval, and adding a LinkedIn node is a one-step extension once credentials are provisioned.
- Image generation requires active OpenAI billing. The workflow routes gracefully to text-only output if generation is skipped.
- The scoring rubric is calibrated for Damilola's voice and audience. A different user would benefit from prompt tuning to their specific style.
