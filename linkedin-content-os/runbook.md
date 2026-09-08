# Runbook: LinkedIn Content OS
### Operating Guide

---

## Daily Use

To generate a post:
1. Open the form URL (bookmark it)
2. Fill 4 to 5 fields and submit
3. Email arrives in 60 to 90 seconds with post text, score, and image if requested
4. Copy the post text, paste into LinkedIn, attach image if included, publish

No n8n access required during normal use.

---

## Form Fields Reference

| Field | Required | Notes |
|---|---|---|
| Mode | Yes | Planned, New Build, or Discovery |
| Topic or URL | Yes | Free text for Planned and New Build, paste a URL for Discovery |
| Notes | No | Tone, angle, specific points to include |
| Generate image? | Yes | Yes generates one via DALL-E, No is text only unless you upload |
| Upload image | No | Upload your own image, overrides generation even if toggle is Yes |

---

## Understanding the Score

**19 to 20/20.** Post is ready. Copy and publish.

**14 to 18/20.** Post is ready but the improvement note is worth reading. One quick edit often pushes it to 19+.

**Below 14/20.** You'll receive a revision alert instead of a ready post. Read the improvement note, then resubmit with a more specific topic or add notes to guide the draft.

---

## Score Dimensions

- **Hook Strength.** If line 1 wouldn't stop you scrolling, resubmit with a sharper angle.
- **Clarity.** If the point isn't clear in 2 sentences, add more context in the Notes field.
- **CTA.** The post should end with a question. If CTA scores low, add "End with a direct question" to Notes.
- **Read Time.** If this scores low, the post is too long. Add "Keep it under 200 words" to Notes.

---

## Image Options

| Scenario | What to Do |
|---|---|
| Want AI to generate an image | Set Generate image? to Yes, leave Upload empty |
| Have your own image ready | Upload it, works regardless of toggle setting |
| No image needed | Set Generate image? to No, leave Upload empty |

Generated images arrive as email attachments. Uploaded images are noted in the email with the filename, so use the file you originally uploaded when posting to LinkedIn.

---

## Troubleshooting

**Email not arriving**
- Check spam folder
- Verify the Gmail credential is still active in n8n, tokens expire and you may need to reconnect
- Check the n8n execution log for errors in the Send Email node

**Post scored below 14**
- Add more specific context in the Notes field
- For Discovery mode, try a more substantive URL, a long-form article rather than a short post
- Resubmit, Claude output has some variance and a second run often scores higher

**Workflow not triggering**
- Confirm the workflow is set to Active in n8n (toggle in top right)
- Use the Production URL, not the Test URL

**Image generation failing**
- Check that the OpenAI API key is active and has billing
- Set Generate image? to No and resubmit for text-only output
- Image is optional, the post quality is unaffected either way

**Discovery mode returning generic content**
- The URL may have returned HTML that was mostly navigation or ads rather than article content
- Try pasting the article text directly into the Topic field instead of the URL
- Add key quotes or ideas in the Notes field

---

## Maintenance

**Monthly**
- Check Gmail OAuth2 credential is still connected under Settings, Credentials
- Review any low-score patterns and adjust the Notes defaults if a particular topic type consistently underperforms

**When changing email address**
- Update the To field in both Send Email nodes (Send Email Ready and Send Email Revision)

**To update the quality threshold**
- Open the Score Check IF node
- Change the condition value (currently 14) to your preferred minimum
- 14/20 is recommended, below 12 lets through noticeably weak posts and above 16 flags too many good ones
