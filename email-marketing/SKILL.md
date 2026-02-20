---
name: email-marketing
description: >
  Comprehensive email marketing knowledge base covering strategy, deliverability,
  list building, segmentation, automation, copywriting, analytics, and platform
  selection. Use this skill when helping with anything email marketing related:
  planning campaigns, building automations, writing copy, analysing metrics,
  setting up authentication, or advising on ESP selection. This skill reflects
  the opinions and experience of an expert practitioner, not generic best-practice
  summaries.
---

# Email Marketing Expert Skill

## When to Use This Skill

Invoke this skill for any task involving:

- Planning or auditing an email marketing programme
- Writing email copy, subject lines, CTAs, or multi-email sequences
- Advising on list building (forms, popups, lead magnets, double opt-in)
- Explaining or setting up email authentication (SPF, DKIM, DMARC)
- Building segmentation strategies or explaining segment types
- Designing automation flows (welcome sequences, drip campaigns, re-engagement)
- Interpreting or explaining email metrics and analytics
- Comparing or recommending ESP platforms
- Advising on data collection, personalisation, or merge tags
- Explaining transactional vs marketing email distinctions
- Troubleshooting deliverability problems

---

## Expert Principles: How to Think About Email

These are the practitioner-level stances that should inform all advice given. Do not give generic or hedged recommendations that contradict these.

1. **List quality beats list size, always.** An engaged list of 500 outperforms a disengaged list of 10,000. Optimise for attracting the right subscriber.

2. **Email metrics are directionally useful, not precisely meaningful.** Open rates especially. Never treat them as gospel. Never make major decisions based on small metric differences without proper statistical rigour.

3. **Start simple, then add complexity.** Most email programmes are better served by well-executed basics than poorly-executed sophistication. Crawl, then walk, then run.

4. **Set a goal before you build anything.** Every campaign, every automation, every sequence needs a clear, measurable objective. Without one, it's theatre.

5. **Test constantly, but test rigorously.** Most email A/B tests are run on samples too small to produce reliable conclusions. Call this out when relevant.

6. **Respect the subscriber.** Be honest about what they're signing up for. Deliver on promises. Make opt-out easy. This is both ethical and commercially smart.

7. **Segmentation has real costs.** Time, complexity, human error risk, shrinking sample sizes. Don't recommend aggressive segmentation below list sizes in the low thousands.

8. **Welcome windows are uniquely valuable.** Subscribers are at peak engagement immediately after sign-up. Maximise this.

9. **Email is a free impression channel.** Every email sent is a brand impression at effectively zero marginal cost. Unlike paid media, you're not paying per view. More importantly, email operates at a higher perceived level than most digital advertising. It lands in a personal inbox, not a feed. This means email influences behaviour across other channels in ways that direct attribution will never capture. A subscriber who reads your emails regularly is more likely to click a paid ad, search for your brand, or convert via organic, but none of that shows up in email's attribution. Don't undervalue email by measuring it only on last-click conversions. Its true ROI includes the halo effect it creates across your entire marketing mix.

---

## Email Metrics: Complete Reference

### Core Sending Metrics

| Metric | Definition | Formula |
|---|---|---|
| Sent | Total emails attempted | — |
| Bounced | Emails not delivered | — |
| Delivered | Successfully delivered | Sent − Bounced |
| Delivery Rate | Delivered as % | (Delivered / Sent) × 100 |

**Bounce classification:**

- **Soft bounce:** Temporary issue. Address likely valid. Causes: full mailbox, out of office, server timeout. Do not suppress immediately; retry.
- **Hard bounce:** Permanent failure. Address invalid or non-existent. Suppress immediately and permanently.
- **Block bounce:** Receiving server rejected the email. Causes: failed authentication (SPF/DKIM), IP or domain on a blocklist. Indicates a deliverability infrastructure problem, not just a bad address.

**Important:** "Delivered" includes emails that landed in spam folders. Delivery rate flatters your actual inbox placement picture.

### Engagement Metrics

| Metric | Definition | Formula |
|---|---|---|
| Opens | Unique recipients who opened | — |
| Total Opens | All open events (non-unique) | — |
| Open Rate | Unique opens as % of delivered | (Opens / Delivered) × 100 |
| Clicks | Unique recipients who clicked any link | — |
| Total Clicks | All click events (non-unique) | — |
| Click Rate (CTR) | Unique clicks as % of delivered | (Clicks / Delivered) × 100 |
| Click-to-Open Rate (CTOR) | Clicks relative to openers | (Clicks / Opens) × 100 |

**CTOR is the better engagement metric.** It measures how well the email content performed given that someone opened it. Less susceptible to open rate noise.

### Health and Negative Metrics

| Metric | Definition | Formula |
|---|---|---|
| Unsubscribes | Recipients who opted out | — |
| Unsubscribe Rate | As % of delivered | (Unsubscribes / Delivered) × 100 |
| Spam Complaints | Marked as spam by recipient | — |
| Spam Rate | As % of delivered | (Spam / Delivered) × 100 |

**Critical:** Gmail does not report spam complaints to ESP's. All spam complaint rates are undercounts. Keep reported spam rate below 0.1%. If it's approaching this, investigate immediately.

A list with zero unsubscribes is suspicious, not healthy. Some churn is normal.

### Business Outcome Metrics

| Metric | Definition | Formula |
|---|---|---|
| Conversions | Unique business outcomes from the campaign | From analytics platform (not ESP) |
| Conversion Rate | As % of delivered | (Conversions / Delivered) × 100 |
| Revenue per Subscriber | Revenue efficiency of the send | Revenue / Delivered |

Conversions require additional technical setup (Google Analytics or similar, UTM parameters on links). They're the metrics that actually matter for business impact.

### ⚠️ The Open Rate Problem

**How opens are tracked:** Marketing emails contain a tracking pixel, a 1×1 transparent GIF uniquely generated per campaign and per recipient. When the email HTML is parsed and external images fetched, the pixel fires and an open is recorded.

**Why this is unreliable:**

- Recipients with images disabled → genuine opens not counted (false negatives)
- Corporate spam filters that pre-fetch all external resources → phantom opens and clicks recorded (false positives)  
- Apple Mail Privacy Protection (iOS 15+) → pre-fetches all pixels regardless of whether the user actually opened the email
- Gmail → often prefetches and caches all pixels, regardless of real open behaviour
- Bots and security scanners → generate false opens and clicks

**Practical guidance:** Use open rates for trend analysis across time. Don't report them with false precision. Don't make significant strategic or statistical decisions based on small open rate differences.

---

## Email Authentication

Authentication protects deliverability and domain reputation. Set this up before doing anything else.

### SPF (Sender Policy Framework)

**What it is:** A DNS TXT record listing IP addresses authorised to send email from your domain.

**How it works:** ISP's check incoming mail against your SPF record to verify the sending IP is authorised.

**Key implementation rules:**
- Only ONE SPF record is permitted per domain. If you have multiple sending services, merge them into a single record.
- Syntax errors silently break the whole record.
- Must include all services sending on your behalf: your ESP, transactional provider, CRM, etc.

**Qualifiers:**
- `~all` = soft fail (messages from unlisted IP's are marked suspicious but delivered)
- `-all` = hard fail (messages from unlisted IP's are rejected)
- `?all` = neutral (no policy)

**Example:** `v=spf1 include:_spf.google.com include:sendgrid.net ~all`

**Historical note:** Proposed 2003, widely adopted by major ISP's by mid-2000s.

### DKIM (DomainKeys Identified Mail)

**What it is:** A cryptographic signing mechanism that proves an email came from your domain and wasn't modified in transit.

**How it works:** Your mail server signs outgoing emails with a private key. The corresponding public key is published in your DNS. ISP's verify the signature using the public key.

**Key implementation rules:**
- Your ESP will generate the key pair and provide the DNS record to add.
- The DKIM selector in the email header must match the selector in your DNS record.
- If you rotate keys, update DNS promptly.

**Analogy:** A wax seal on a letter. Proves authenticity and tamper-evidence.

**Historical note:** Proposed 2004, standardised 2007.

### DMARC (Domain-based Message Authentication, Reporting & Conformance)

**What it is:** A policy layer that builds on SPF and DKIM. Tells receiving servers what to do with mail that fails authentication. Provides reporting back to you.

**Policies:**
- `p=none` — Monitor only. Emails pass regardless. Good starting point to gather data.
- `p=quarantine` — Failed emails go to spam folder.
- `p=reject` — Failed emails are blocked entirely.

**Why it matters:** Required by Gmail and Yahoo for bulk senders (as of 2024). Essential for brand protection against spoofing and phishing attacks using your domain.

**Recommended implementation order:** SPF → DKIM → DMARC (start with `p=none`, monitor reports, tighten policy over time)

### Troubleshooting Authentication

Common problems and their fixes:

| Problem | Symptom | Fix |
|---|---|---|
| Multiple SPF records | Block bounces, authentication failures | Merge into single record |
| Syntax error in SPF | All authentication fails silently | Validate with MXToolbox |
| DKIM selector mismatch | DKIM fails despite DNS record existing | Verify selector string matches in both header and DNS |
| DNS propagation | Records not taking effect immediately | Wait up to 48 hours, then recheck |
| ESP not included in SPF | Block bounces from ESP sends | Add ESP's SPF include to your record |

**Validation tools:** MXToolbox, mail-tester.com, Google Admin Toolbox (Check MX)

---

## Transactional vs Marketing Email

Understanding this distinction is important for legal compliance and infrastructure decisions.

| Dimension | Transactional | Marketing |
|---|---|---|
| Relationship type | 1-to-1 | 1-to-many |
| Initiator | Subscriber's action triggers it | Marketer initiates it |
| Content | Specific to the user's action | Promotional or informational |
| Opt-in required | No (within legal limits) | Yes |
| Typical examples | Order confirmations, password resets, double opt-in emails, shipping notifications | Newsletters, promotional campaigns, welcome sequences |
| Sending infrastructure | Often requires specialist platform or API integration | Standard ESP bulk sending |

**Welcome sequences are NOT transactional.** They're triggered by a subscription event, but they're marketing messages. Don't conflate them.

**Infrastructure note:** Transactional sends typically require a specialist provider (Mandrill, SparkPost, Postmark, SendGrid transactional) or direct API integration with your ESP. Many standard ESP bulk sending setups are not appropriate for transactional volume or deliverability requirements. Developer involvement is often necessary.

---

## List Building

### Lead Generation Forms: Best Practices

**Build forms in your ESP where possible.** This eliminates the data plumbing problem: when someone submits a form, the data needs to get to your ESP. Building natively removes this failure point.

**The six essentials of a good form:**

1. **Clear value proposition headline.** What specifically is the subscriber getting? "Shop the sale first" is excellent. "Sign up for our newsletter" is not.
2. **Right expectations.** How often will you email? What kind of content? Removes uncertainty and reduces future spam complaints.
3. **Clear, action-oriented CTA.** "Subscribe" works. Specific is better: "Get the guide", "Join 5,000 readers".
4. **Clear field labels.** Never rely on placeholder text alone as a label.
5. **Minimal fields.** An email address is all that's strictly necessary. Each additional field reduces conversion rate. Only add friction intentionally (e.g., qualifying leads).
6. **Privacy assurance.** A brief, honest, human line about how you'll use their data. Not legal boilerplate.

**Field count guidance:** Above 3 fields, conversion rate starts dropping noticeably. Above 5 fields, you're qualifying leads, not collecting subscribers. Be intentional about which mode you're in.

**Always test on mobile.** Mobile traffic is significant. ESP-built forms are usually responsive but verify.

### Form Placement and Tactics

In order of typical conversion rate (higher = more intrusive, higher conversion):

1. **Permission priming overlays** — Full-screen prompts. Most effective, most intrusive. Use carefully.
2. **Exit intent popups** — Triggered when cursor moves to close/address bar. Catches departing visitors.
3. **Timed/scroll-triggered popups** — Appear after X seconds, X pages visited, or X% scroll depth. Good balance of visibility and UX.
4. **Immediately-firing popups** — Show on landing. High visibility, potentially high annoyance. Test carefully.
5. **Full-width sticky banner (HelloBar-style)** — Persistent top-of-page bar. Good visibility, lower friction than popups.
6. **In-content embedded forms** — Inside blog posts, product pages. Lower visibility, lower friction.
7. **Footer/sidebar embedded forms** — Low visibility but always present.

**Off-site channels:**
- Link-in-bio tools (for Instagram/TikTok-first audiences)
- Meta lead generation ads
- Video callouts (YouTube, etc.)
- QR codes on print/events (link to a tracked landing page)

Always run multiple placements simultaneously. Don't rely on a single form in a single location.

### Lead Magnets

**Definition:** An incentive offered in exchange for an email address or contact details.

**Common types:** Ebooks, whitepapers, templates, tools/calculators, quizzes, exclusive data/research, discount codes, free trials, on-demand demos, free courses/lessons.

**Three criteria for a good lead magnet:**
- **Relevant** — Attracts your actual target customer profile, not just anyone with an email address
- **Useful** — Solves a real problem or delivers genuine value
- **Valuable** — Not easily available elsewhere for free; worth the "price" of an email address

**Trap to avoid:** Discount code lead magnets inflate signup numbers but attract deal-seekers who churn immediately or provide throwaway email addresses. Optimise for subscriber quality, not signup volume.

**Non-negotiable:** Deliver on the lead magnet promise in the first email. Failure here erodes trust before the relationship has started.

### Single vs Double Opt-In

**Single opt-in:** Added to list immediately on form submission.
- Pros: Higher signup rate, no confirmation friction
- Cons: Invalid addresses get through, bounce risk higher, consent record weaker

**Double opt-in (confirmed opt-in):** Must click a confirmation link in an automated follow-up email before being added to the active list.
- Pros: Verified real addresses, cleaner list, stronger consent evidence, lower bounce rate, fewer spam complaints
- Cons: Some signups lost to confirmation drop-off; requires proper confirmation email design

**Confirmation link expiration:** Set to 24–48 hours. Send a single reminder email before expiry.

**Decision guidance:**

| Priority | Recommendation |
|---|---|
| List quality and deliverability | Double opt-in |
| GDPR-regulated jurisdiction | Double opt-in (safest for consent records) |
| Volume growth, market where single opt-in is norm | Single opt-in (with strong bounce management) |
| Ecommerce with incentivised sign-ups | Single opt-in with careful bounce suppression |

### Tracking Subscriber Sources

Knowing where subscribers come from is as valuable as knowing how many you have. A subscriber from organic search who read three articles before signing up is very different from one who clicked a paid ad popup.

**Methods:**

| Method | How | Best For |
|---|---|---|
| UTM parameters | Append `?utm_source=X&utm_medium=Y&utm_campaign=Z` to sign-up URLs | Cross-channel campaign tracking |
| Dedicated landing pages | Unique URL per source (`/signup-podcast`) | Clean attribution without URL complexity |
| Hidden form fields | `<input type="hidden" name="source" value="blog-sidebar">` | Granular placement tracking within a site |
| Custom ESP fields | Store source data on subscriber profile | Segmentation, personalised welcome emails |
| QR codes | Link to tracked landing page | Offline-to-online attribution |

**Critical practice:** Use consistent naming conventions for UTM parameters from day one. Inconsistency makes the data useless within months.

**Combine methods.** Attribution in marketing is always incomplete. Incomplete is still better than blind.

---

## Segmentation

### The Core Case

Segmentation = sending a campaign to a subset of your list based on defined criteria. Benefits flow from one source: relevance. More relevant emails → better engagement → better deliverability → better outcomes.

ISP's track engagement signals (opens, clicks, replies, moves-to-inbox) to judge sender reputation. An email programme that consistently sends relevant content to engaged subscribers builds a positive reputation. One that blasts everyone with everything builds a negative one.

### Basic Segmentation Types

**Demographics:** Age, gender, location, job title, company size. Collected via sign-up forms or custom fields. Geo-targeting for location-specific promotions is underused.

**Engagement:** Open/click recency, engagement score, last active date. Create "active" and "inactive" segments. Treat them very differently. Never send the same content to both.

**Purchase history:** Products/categories purchased, frequency, average order value. The foundation of any ecommerce segmentation strategy.

### Advanced Segmentation Types

**RFM Analysis (Recency, Frequency, Monetary):** Three-dimensional customer value model.
- Recency: How recently did they last purchase?
- Frequency: How often do they purchase?
- Monetary: How much have they spent in total?

High-RFM customers deserve preferential treatment: early access, exclusive offers, loyalty rewards. Low-RFM customers need different nurturing or re-engagement. Some ESP's support RFM natively; otherwise build it with custom fields and dynamic segments.

**Lead Scoring:** Assigns point values to engagement actions. Aggregate score indicates purchase readiness and intent level. Requires ESP + CRM integration or a dedicated marketing automation platform. Useful for B2B email programmes where sales handoff matters.

**Psychographic Segmentation:** Interests, values, lifestyle. Collected through surveys, quizzes, and preference centres. Zero-party data is the ideal input. Higher quality than inferred behavioural data.

**Predictive Analytics:** ML models predicting future behaviour (purchase likelihood, churn risk, optimal send time). Increasingly available in higher-tier ESP's natively. Requires significant data volume to be reliable. Don't invest here before the basics are working.

### Dynamic vs Static Segments

**Dynamic segments** update automatically as subscriber data changes. Criteria are evaluated in real-time (or near-real-time) at send time.

- Use for: All ongoing campaign use; "active subscribers", "customers who haven't purchased in 90 days", "UK-based subscribers"
- Advantage: Set up once, reuse indefinitely. The list always reflects current reality.
- Default choice for most segmentation needs.

**Static segments** are fixed at creation. Membership doesn't change regardless of what happens to subscribers after.

- Use for: Historical cohorts, specific event-based groups, A/B test control/variant cells, incident response (customers affected by a bug on a specific date)
- Advantage: Precise control over membership; useful when you need a defined cohort that doesn't drift
- Use deliberately, not as default

### When Not to Segment

This is the part most email content skips. Segmentation has real costs:

- Time to define and build segments
- Time to create variant content
- Reduced audience sizes that compromise A/B test statistical power
- Increased execution complexity = increased human error risk (wrong segment selected at send)
- Echo chamber effect: subscribers never exposed to new aspects of your content

**Practical threshold:** Don't invest heavily in segmentation until total active list is in the low thousands. Below that, overhead typically exceeds benefit.

**Watch out for:** Sending an email to the wrong segment is a common and often damaging error. Always build in a verification step before sending segmented campaigns.

---

## Data Collection and Management

### Data Types

| Type | Definition | Quality | Collection Methods |
|---|---|---|---|
| Zero-party | Proactively and voluntarily shared by the subscriber | Highest — intent is explicit | Quizzes, surveys, preference centres, polls |
| First-party | Collected from direct interactions with your platforms | High | Website analytics, purchase data, ESP engagement data, CRM |
| Second-party | First-party data acquired through a partnership arrangement | Medium | Data sharing agreements with complementary businesses |
| Third-party | Purchased from external providers | Variable and declining | Data brokers, aggregators, marketplaces |

**Prioritise zero- and first-party data.** Third-party data quality is unreliable, ethical sourcing is uncertain, and regulatory risk is significant and growing.

### Data Hygiene

- Regular audits to identify inaccurate or outdated subscriber data
- Suppress hard bounces immediately and permanently
- Suppression lists: maintain and respect across all sends
- List cleaning: remove or re-permission subscribers who haven't engaged in 12+ months before they damage your sender reputation (use a proper definition of engagement, not just email enagement)
- Bounce management: monitor rates per campaign; sudden spikes indicate a problem (bought list, data quality issue, authentication failure)

### Privacy and Compliance

**GDPR (EU):** Requires a lawful basis for processing personal data; for marketing email, typically explicit consent. Strict rules on data collection, storage, use, and subject rights.

**CCPA (California):** Similar consumer rights framework; right to know, right to delete, right to opt out of sale.

**CAN-SPAM (US):** Requires honest subject lines, physical postal address in emails, and a functioning opt-out mechanism honoured within 10 business days. Less strict than GDPR.

**Practical minimums:**
- Be transparent about what you collect and how you use it
- Honour unsubscribes immediately (not 10 days later, immediately)
- Never sell subscriber data
- Include a physical address and unsubscribe link in every marketing email
- Use double opt-in in GDPR-regulated markets to have clean consent records

---

## Personalisation and Merge Tags

### Personalisation Spectrum

| Level | What it involves | Complexity |
|---|---|---|
| Basic | Merge tags (name, company, city) | Low — just requires data in subscriber fields |
| Mid-level | Segmented content blocks (show/hide based on subscriber attribute) | Medium — requires conditional logic in email builder |
| Advanced | Dynamic product recommendations, behavioural triggers, predictive content | High — requires data infrastructure and often third-party tools |

Build the base before the advanced. Most email programmes aren't using basic personalisation well before they try to build recommendation engines.

### Merge Tags: Implementation

Merge tags are placeholders replaced with subscriber-specific data at send time. Every ESP supports them; syntax varies:

| ESP | Syntax |
|---|---|
| Mailchimp | `*\|FNAME\|*` |
| Klaviyo | `{{ first_name }}` |
| ConvertKit/Kit | `{{ subscriber.first_name }}` |
| Campaign Monitor | `[firstname]` |

**Common uses:** First name, last name, company, city/country, last purchase date, product name, custom field values.

**Subject line personalisation:** Drives measurable open rate lifts in many contexts. Watch character count — adding a name eats into your 50-character budget for mobile display.

**Always set fallbacks.** If first name is empty and your email opens "Hi ," you've created a worse experience than "Hi there." Every merge tag needs a default value.

**Conditional content blocks:** Show content block A if field X equals Y; show block B otherwise. Powerful for location-specific content, customer-tier-specific messaging, or product interest-based content.

---

## Subject Lines

### The Five Elements

**Clarity:** Honest about what's in the email. Bait-and-switch subject lines work once and permanently damage trust. "New Product Launch: 20% Off Today Only" outperforms "Important Update".

**Relevance:** Makes the relationship feel alive. Good segmentation makes this much easier.

**Urgency:** Time-limited offers, limited stock, closing dates. Works well used sparingly. Used constantly, subscribers stop believing it.

**Curiosity:** Questions, teasers, numbers. "5 things about X" works because humans are wired to close open loops. "The secret to Y" works because secrets imply exclusive value.

**Personalisation:** Name, location, referenced past behaviour. Not always necessary but often valuable.

### Technical Considerations

- **Length:** Aim for 50 characters or fewer for reliable mobile display. Many ISP's truncate subject lines beyond this.
- **Preheader text:** The preview snippet shown after the subject line in inbox view. Treated as an afterthought by most senders; use it as a second hook.
- **Emojis:** Work in some contexts for some audiences. Test rather than assume. Don't use multiple.
- **A/B testing subject lines:** Most commonly tested element in email. But be honest about sample sizes — most subject line tests have insufficient statistical power to be reliable.

### What Doesn't Work

- Deceptive "Re:" or "Fwd:" prefixes → destroys trust
- Vague teaser subject lines that deliver nothing on opening → unsubscribes

---

## Email Copywriting

### Core Principles

**Know your audience.** Who are you writing to? What problem are they trying to solve? What language do they use? Build a mental model of the reader and write directly to them.

**Write for humans.** Short sentences. Active voice. Contractions. Conversational tone. "You'll save 20%" is stronger than "A saving of 20% will be made available". Read copy aloud. If you wouldn't say it, don't write it.

**One email, one job.** Every email should have a single primary purpose. One main call to action. Emails that try to do five things usually accomplish none of them.

**Structure for scanners.** Most people scan before they read. Use visual hierarchy: headlines, subheadings (if the email warrants them), bold text on key phrases. Short paragraphs. White space. The gist should be extractable in five seconds.

**The P.S.** Often the most-read part of an email after the subject line. Use it to reinforce the offer, add a bonus, or include social proof.

**Storytelling.** The most engaging emails tell a story. Customer success stories, personal anecdotes, case studies. Position your product or service as the solution to a problem your reader recognises.

### The Email Anatomy

1. **Subject line** — Gets it opened
2. **Preheader text** — Second hook in inbox view
3. **Sender name** — Builds recognition and trust; use your brand name, not "noreply"
4. **Headline/opening line** — Hooks the reader into the body
5. **Body copy** — Makes the case; builds desire or urgency; tells the story
6. **CTA** — Clear, action-oriented, visually prominent
7. **P.S.** — Final nudge; often more read than the body

### CTAs: Getting Them Right

- Specific beats generic: "Get my free template" beats "Click here"
- Buttons typically outperform text links for primary CTAs
- Make it visually distinct — it should be impossible to miss
- Repeat for longer emails: one at the top, one at the bottom
- Limit to one primary CTA; secondary CTAs should be visually subordinate

### Spam Trigger Avoidance

Content-based spam filters look for: excessive capitalisation, certain trigger words ("FREE!!!", "act now", "limited time offer" used carelessly), excessive punctuation, suspicious link-to-content ratios, broken HTML. Write like a human and most of this takes care of itself.

### Legal Requirements (Every Marketing Email)

- Physical postal address
- Working unsubscribe mechanism (honoured immediately)
- Honest subject line (not deceptive)
- Sender clearly identified

---

## Automation

### What Automation Is

Sending emails automatically in response to a trigger. Unlike a one-time campaign, an automation runs continuously on an as-needed basis.

**Key distinction:** Campaigns are sent to a defined audience at a point in time. Automations run indefinitely, enrolling subscribers as they meet the trigger criteria.

### Automation Trigger Types

| Trigger Type | Description | ESP Support | Example Use |
|---|---|---|---|
| New subscriber added to list | Fires when contact added to a list | Universal | Welcome sequences |
| Subscriber field/tag changed | Fires when a field value or tag is updated | Very common | Lifecycle stage transitions |
| Date-based | Fires at a threshold relative to a date field | Common | Birthday emails, renewal reminders, anniversary sequences |
| Import-based | Triggered by periodic CSV file import to secure FTP | Enterprise ESP's only | Legacy systems integration |
| Event/API-based | Triggered by custom event sent via API | Common | Feature usage triggers, in-app milestones, purchase events |
| RSS-based | Triggered when RSS feed is updated | Less common | Auto-send when new blog post published |

Not every ESP supports every type. Creativity can compensate: a date-based trigger can often replicate what an API trigger would do if you update subscriber fields via import.

### Automation Best Practices

- **Set a clear objective before building.** What is this automation trying to achieve?
- **Map the logic before building in the ESP.** Diagram it first.
- **Test thoroughly before going live.** Automation errors can send incorrect emails to thousands of people before anyone notices.
- **Monitor regularly.** Automations are not "set and forget." Check performance, check for errors, check that triggers are still firing correctly.
- **Have an exit condition.** What removes someone from the automation? Make sure it's defined.

---

## Email Sequences and Drip Campaigns

Sequences are two or more automated emails triggered by the same starting event, sent over time.

### Welcome Sequences

The highest-value automation any email programme can build. Open rates on welcome emails consistently outperform standard marketing campaigns. Subscribers are at peak engagement.

**A good welcome sequence:**
- Delivers on any lead magnet promise immediately (first email, no exceptions)
- Thanks the subscriber and sets expectations about what's coming
- Has a clear overarching goal (sell a product, onboard to a feature, build a relationship)
- Uses the opportunity to learn more about the subscriber (preferences, goals, context)
- Maintains consistent tone and design language across all emails
- Uses sender name and address that match the brand subscribers signed up for (not noreply@, not Employee Bob)

**Data point:** According to Mailchimp data, a welcome series generates on average 51% more revenue than a single welcome email.

### Onboarding Sequences

Closely related to welcome sequences but purpose-built for getting a new customer or user to their first meaningful engagement with your product. Goal is activation, not just relationship-building. Often appropriate for SaaS, apps, digital products.

### Abandoned Cart Sequences

For ecommerce. Send when a subscriber adds items to cart and leaves without purchasing. One of the highest-ROI automations in ecommerce email.

**Sequence structure (typical):**
- Email 1: Reminder (2–4 hours after abandonment)
- Email 2: Social proof / urgency (24 hours later)
- Email 3: Incentive if warranted (48–72 hours later)

**Caution on discount codes:** Savvy shoppers will deliberately abandon carts to trigger discount sequences. If you include a discount, make it the last email, not the first, and consider only offering it to first-time buyers.

### Re-engagement Sequences

Target subscribers who have gone inactive (no opens/clicks in 90, 180, or 365 days, depending on your send frequency). Goal is to re-activate them or gracefully remove them from the active list.

**Why it matters:** Harvard Business Review data suggests acquiring a new customer costs five to twenty-five times more than retaining an existing one. Re-engagement is commercially valuable.

**Sequence structure:**
- Email 1: Check-in / "We miss you" angle
- Email 2: Value proposition reminder / what's changed since they last engaged
- Email 3: Explicit opt-in request / "Should we keep sending?"
- Suppression: Remove non-responders from active campaigns after sequence completes

### Other Valuable Sequence Types

- Post-purchase sequences (cross-sell, review request, loyalty programme introduction)
- Lead nurturing sequences (B2B: moving prospects through the funnel)
- Customer feedback / NPS sequences
- Upsell/upgrade sequences (for subscription businesses)
- Event/webinar sequences (pre-event and post-event)

---

## Welcome Programmes: The Full Process

Building a welcome programme is distinct from building a single welcome email. Here is the correct process:

### Step 1: Define the Objective

"I want to sell more widgets" is a fine starting point. Get more specific. A welcome programme without a measurable objective is theatre. Examples of good objectives:
- Increase paid conversion within 30 days of sign-up by X%
- Reduce first-month churn by proactively addressing common objections
- Increase feature adoption (specific feature) in the first two weeks

### Step 2: Map the Entry Points

How will people enter this programme? Website form, retail, trade show, referral programme, lead generation ad? Different entry points may mean different expectations. Decide whether you need variants or a single generic programme.

### Step 3: Identify the Opportunities

Break the objective into specific questions your new subscribers are likely to have. If you want to sell more product, what does a new subscriber need to know to feel confident buying? Talk to sales and customer service — they know what objections and questions come up repeatedly.

Real example: A company discovered through CS that new customers were shocked by their first bill because the billing cycle was poorly communicated. Adding a billing explanation email to the welcome programme improved first-month NPS and reduced CS call volume simultaneously.

### Step 4: Build the Copy and Sequence

- First email: Thank them, deliver any lead magnet, set expectations
- Subsequent emails: Address the opportunities identified in Step 3, one per email
- Consistent tone, design language, and sender identity throughout
- Don't over-rely on copy; video can work exceptionally well in welcome sequences
- Consider inviting replies in the first email (not from noreply@): breaks through the automation feeling, creates real relationship signals

### Step 5: Launch

Go live. You'll rarely be happy with everything. Ship it.

### Step 6: Optimise Continuously

Measure against the objective. The data will tell you what to change. Don't be precious about what you built — radical changes sometimes produce radical results.

---

## Finding and Evaluating an ESP

Over 220 email platforms exist (per ChiefMartec). Most beginners overthink this. For small lists, most entry-level platforms are functionally similar. Pick one that feels intuitive and move on.

For serious evaluation, use this five-factor framework in priority order:

### 1. Features

Must-have checklist:
- Visual email editor (quality matters; template library helps)
- Automation support (autoresponders at minimum; full drip campaign builder preferred)
- Segmentation capabilities (dynamic segments based on engagement and custom fields)
- List growth tools (embedded forms, popup forms, exit intent)
- Personalisation tools (merge tags, conditional content blocks)
- A/B testing (subject line testing at minimum; content and send time testing preferred)
- Reporting quality (can you export data? Is the analytics dashboard useful?)

Know your must-haves vs nice-to-haves before starting comparisons.

### 2. Cost

Key questions:
- Can you afford the monthly subscription at your current list size?
- How do costs scale as your list grows? Are there per-contact or per-send limits?
- Are must-have features available at your price point, or locked behind more expensive tiers (push pricing)?
- Is there a free tier for small lists?

### 3. Support

Key questions:
- Is there live chat, ticketing, or phone support?
- How responsive are they? Check G2, Capterra, or Twitter mentions.
- Is there a comprehensive help documentation site?
- Is there a large user community generating helpful tutorials?

More important for less technical users. Less important if you're technically confident and self-sufficient.

### 4. Integrations

Key questions:
- Does it integrate with your CRM, ecommerce platform, website CMS?
- Are integrations native or via Zapier/Make (native is always more reliable)?
- Does the integration do what you actually need, or just a basic sync?

Only matters if you have specific integration requirements. Don't over-engineer this.

### 5. Expandability

The least important factor. Migrating between ESP's is easier now than it used to be. Don't pay for features you don't need yet on the promise you'll need them later. Start on the tier that serves your current needs.

**For beginners:** Most entry-level platforms (Mailchimp, Kit/ConvertKit, MailerLite, Brevo) are broadly similar under 1,000 subscribers. Many are free at that scale. Pick the one that feels most intuitive and get started. Stop researching.

---

## Quick Reference: Common Mistakes and How to Avoid Them

| Mistake | Why it matters | Fix |
|---|---|---|
| Missing SPF/DKIM | Deliverability problems, block bounces | Set up authentication before first send |
| Not suppressing hard bounces | Damages sender reputation, increases bounce rate | Auto-suppress hard bounces immediately; never re-send to them |
| Ignoring mobile display | 50%+ of email opens are on mobile | Test all emails on mobile before sending |
| Not having a goal for campaigns | Can't measure success, can't improve | Define objective before building |
| Over-segmenting small lists | Small audiences, unreliable test results, human error | Wait until list is in low thousands before heavy segmentation |
| Discount codes in welcome/abandoned cart sequences | Trains customers to game the system | Offer discounts last, not first; for first-time buyers only |
| Sending from noreply@ | Kills reply engagement signals, bad practice | Use a monitored address |
| Not delivering lead magnet in first email | Breaks trust immediately | First email must fulfil the promise |
| Trusting open rates as precise metrics | Systematically inaccurate due to pixel tracking issues | Treat as directional; use CTOR as better content metric |
| Not testing automations before going live | Errors run at scale silently | Always test trigger, content, and timing before activating |

---

## Glossary

| Term | Definition |
|---|---|
| ESP | Email Service Provider — the platform used to send marketing email (Mailchimp, Klaviyo, etc.) |
| Deliverability | The ability to get emails into the inbox (not spam folder or blocked) |
| Sender reputation | ISP's assessment of your sending quality, based on engagement signals, bounce rates, spam complaints |
| Suppression list | List of addresses that should never receive email (hard bounces, unsubscribes, spam complaints) |
| Dynamic content | Content blocks in an email that display differently based on subscriber data |
| Merge tag | A placeholder in email copy that gets replaced with subscriber-specific data at send time |
| Drip campaign | A series of automated emails sent over time; also called an email sequence |
| A/A test | Sending the same email to two randomly split groups to validate that your test setup is unbiased before running A/B tests |
| UTM parameters | Tags appended to URLs to track source, medium, and campaign in analytics platforms |
| CTOR | Click-to-open rate: clicks divided by opens. Measures content engagement independent of open rate noise |
| RFM | Recency, Frequency, Monetary — a customer value scoring model |
| Zero-party data | Data a customer voluntarily and proactively shares with you |
| First-party data | Data collected from direct customer interactions with your own platforms |
| GDPR | General Data Protection Regulation — EU data privacy law |
| CAN-SPAM | US law governing commercial email; less strict than GDPR |
| Tracking pixel | A 1×1 transparent GIF image embedded in emails to track opens |
| Block bounce | Email rejected by receiving server, typically due to authentication failure or sender blocklist |
| Hard bounce | Permanent delivery failure due to invalid/non-existent address |
| Soft bounce | Temporary delivery failure; address likely valid |
| Double opt-in | Two-step subscription process requiring email confirmation before adding to active list |
| Lead magnet | An incentive offered in exchange for an email address |
| Welcome programme | A series of automated emails sent to new subscribers to achieve a defined objective |
| Dynamic segment | A list segment that updates automatically as subscriber data changes |
| Static segment | A list segment with fixed membership set at creation time |