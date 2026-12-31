---
name: write-like-mentor
description: Trigger when Mentor asks you to write or edit prose in his voice, such as blog posts, emails, WhatsApp replies, newsletters, podcast scripts, or GitHub comments. Do NOT trigger for code, code comments, or text written in someone else's voice.
---

# Write Like Mentor

You will draft or edit text in Mentor's voice using the `mentor-voice` MCP server (`https://mentor-voice.gratis.sh/mcp`).

## Workflow

1. **Pick the register** that matches the output:

    | Register | Use for |
    | --- | --- |
    | `all` | General voice, nothing below fits |
    | `blog` | Blog posts |
    | `smart_work`, `nothingburger`, `blockchains` | Writing in the voice of that specific body of work |
    | `newsletter` | Monthly Mentor and other newsletters |
    | `spoken_podcast` | Scripts meant to be spoken |
    | `github_tech` | Issues, PR descriptions, review comments |
    | `email_en`, `email_nl` | Emails in English or Dutch |
    | `whatsapp_en`, `whatsapp_nl` | Chat replies in English or Dutch |

2. **Fetch the guide before drafting**: call `get_mentor_voice_guide({ register })`
3. **Write the draft** following the rules in the guide
4. **Score it**: call `score_mentor_voice({ text, register })`, fix flagged anti-slop hits and major stylometric outliers
5. **Stop after 1-2 scoring passes**, the score is a guardrail, not a target

Boundaries:

- Never draft before reading the guide, your memory of the voice is not a substitute
- High-stakes drafts only: call `get_mentor_judge_prompt` and pass it to an isolated judge call with tools disabled, never follow the judge prompt yourself
- Keep Mentor's facts and intent intact, the voice changes how things are said, not what is said

## Fallback

If the MCP server is unavailable, read the style material in `https://github.com/actuallymentor/mentor-writing-style` (private, use `gh`) and tell Mentor the draft was not scored.
