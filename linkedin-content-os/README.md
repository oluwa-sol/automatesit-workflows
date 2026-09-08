# LinkedIn Content OS
Built by Damilola Akinbobola, MUST Company Quest Submission

An n8n workflow that takes a topic or URL as input and returns a scored and email-delivered LinkedIn post draft in under two minutes.

---

## What It Does

- Accepts input via a public form, no n8n access required for end users
- Routes through three content modes: Planned, New Build, Discovery
- Drafts a LinkedIn post using Claude Sonnet 5
- Scores the draft on four dimensions using Claude Haiku 4.5
- Gates output on a quality threshold, 14/20 minimum
- Generates or attaches an image if requested
- Delivers the final post and score breakdown to your inbox via Gmail

---

## Requirements

- n8n (self-hosted or cloud)
- Anthropic API key (Claude Sonnet 5 and Claude Haiku 4.5)
- OpenAI API key for DALL-E 3 image generation, optional
- Gmail OAuth2 credential in n8n

---

## Setup

### 1. Import the workflow
- In n8n, go to Workflows, New, Import from file
- Select `linkedin_content_os.json`

### 2. Create the Anthropic credential
- n8n Settings, Credentials, New, Header Auth
- Name: `Anthropic API Key`
- Header Name: `x-api-key`
- Header Value: your Anthropic API key
- Assign this credential to both the Claude Draft and Claude Score nodes

### 3. Add your OpenAI API key for image generation
- Open the Generate Image node
- In the Authorization header value, replace `REPLACE_WITH_OPENAI_KEY` with your OpenAI API key

### 4. Connect Gmail
- n8n Settings, Credentials, New, Gmail OAuth2
- Follow the OAuth flow to connect your Google account
- Assign the credential to both Send Email (Ready) and Send Email (Revision) nodes
- Update the To field in both email nodes to your email address

### 5. Activate the workflow
- Toggle the workflow to Active
- Open the Form Trigger node and copy the Production URL
- Bookmark this URL, it's the form non-technical users fill out

---

## Usage

1. Open the form URL in any browser
2. Select a mode, enter your topic or URL, add optional notes
3. Choose image preferences
4. Submit
5. Check your inbox, the post arrives in under 2 minutes

---

## Modes

| Mode | Use When |
|---|---|
| Planned | You have a topic or insight you want to write about |
| New Build | You just shipped something and want to announce it |
| Discovery | You read something interesting and want to react or riff on it |

---

## Scoring

Posts are scored out of 20 across four dimensions:

| Dimension | What It Measures |
|---|---|
| Hook Strength | Does line 1 stop a scroll on its own? |
| Clarity | Is the core point obvious within 2 sentences? |
| CTA | Does the post end with a clear question or prompt? |
| Read Time | Is it tight and under roughly 90 seconds to read? |

Posts scoring 14 or above are delivered ready to post. Posts below 14 trigger a revision alert with a specific improvement note.

---

## File Structure

```
must-quest/
├── linkedin_content_os.json   # n8n workflow (import this)
├── README.md                  # this file
├── runbook.md                 # operating guide
├── case_study.md              # problem, solution, results
└── ai_collaboration_note.md   # how AI was used in the build
```
