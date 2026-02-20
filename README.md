# Email Marketing Skill for Claude

A skill that gives Claude deep, opinionated expertise in email marketing. Covers strategy, deliverability, list building, segmentation, automation, copywriting, analytics, and ESP selection.

This isn't a generic best-practice summary. It reflects the experience and opinions of a practitioner.

## What's covered

- **Email authentication** — SPF, DKIM, DMARC setup and troubleshooting
- **Metrics** — Complete reference including the open rate problem, CTOR, and business outcome metrics
- **List building** — Forms, popups, lead magnets, single vs double opt-in, source tracking
- **Segmentation** — Demographics, engagement, RFM analysis, dynamic vs static segments, when *not* to segment
- **Data collection** — Zero/first/second/third-party data, hygiene, privacy compliance (GDPR, CAN-SPAM, CCPA)
- **Personalisation** — Merge tags across ESPs, conditional content, fallback values
- **Copywriting** — Subject lines, CTAs, email anatomy, spam trigger avoidance
- **Automation** — Trigger types, welcome sequences, abandoned cart, re-engagement, drip campaigns
- **ESP selection** — Five-factor evaluation framework for choosing a platform
- **Transactional vs marketing email** — Legal and infrastructure distinctions

## Usage

### Claude Code

Clone the repo, then add the skill directory path to your project or user settings in `.claude/settings.json`:

```json
{
  "skills": [
    "/path/to/email-marketing-skill/email-marketing"
  ]
}
```

### Claude.ai

Add the contents of `email-marketing/SKILL.md` as custom instructions in a [Claude.ai project](https://claude.ai).

### API / other integrations

Include the contents of `email-marketing/SKILL.md` in your system prompt.

## Examples

Once Claude has access to the skill, ask about anything email marketing related:

- "Help me plan a welcome email sequence"
- "What's wrong with my deliverability?"
- "Write subject lines for a product launch campaign"
- "Should I use single or double opt-in?"
- "Compare Mailchimp and Klaviyo for my use case"
- "Set up SPF and DKIM for my domain"

## Contributing

Contributions are welcome. If you have practitioner-level insights to add, open a PR. Keep the tone opinionated and practical — this skill deliberately avoids wishy-washy "it depends" advice where a clear recommendation is warranted.

## License

MIT
