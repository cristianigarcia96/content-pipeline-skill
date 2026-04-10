---
name: content-pipeline
description: >-
  Multi-agent copy generation pipeline. Three-stage process: Brief Agent ->
  Copy Agent -> Polish Agent. Pulls brand guidelines from Notion, collects
  human feedback between stages, exports publication-ready copy as .docx.
  Use when asked to: "write a blog post", "create content", "run the content
  pipeline", "draft copy", "generate a blog", "content pipeline", or when a
  content brief is provided for execution.
---

# Content Pipeline — Multi-Agent Copy Generation

Three-stage sequential pipeline with human feedback loops between each stage.
Each agent builds on the previous stage's output + user feedback.

---

## Setup Phase — Load Brand Context

Before any stage begins, pull the brand foundation from Notion.

> **CONFIGURATION REQUIRED:** Replace the Notion page IDs below with your own.
> See `CONFIG.md` for setup instructions.

1. **Fetch the unified style guide** from Notion:
   - Page ID: `YOUR_STYLE_GUIDE_PAGE_ID`
   - Read and internalize all sections: voice, tone spectrum, sentence patterns, word bank, emotional levers, CTA patterns, formatting, templates, checklist, AI patterns to avoid

2. **Fetch the reference library** from Notion:
   - Page ID: `YOUR_REFERENCE_LIBRARY_PAGE_ID`
   - Use reference posts/pages as calibration examples for tone/rhythm

3. **Fetch product/service deep-dives** if the content involves specific offerings:
   - Page ID: `YOUR_PRODUCT_DEEP_DIVES_PAGE_ID`
   - Use for accurate specs, features, certifications, and messaging

4. **Check the content tracker** for context on the target piece:
   - Page ID: `YOUR_CONTENT_TRACKER_PAGE_ID`
   - Match the requested content to any existing tracker entry for priority/status context

After loading, confirm to the user:
> "Brand guidelines loaded. Ready for Stage 1."

Then determine the pipeline mode:
- **Mode A: Brief Provided** — User supplies a content brief (docx, pasted text, or tracker reference). Skip to Stage 1 Review.
- **Mode B: Brief Generation** — User provides a topic/goal. Brief Agent generates the brief.

---

## Stage 1: Brief Agent

**Role:** Strategic content planner. Takes a topic or raw input and produces a structured content brief that guides all downstream copy.

### If Mode B (generating the brief):

Ask the user for the minimum inputs needed:
1. **Topic or page goal** — What is this content about?
2. **Content type** — Blog post, product page, landing page, etc.
3. **Target keywords** (if known) — Or note that you'll recommend them
4. **Internal pages to link** (if known)

Then generate a brief matching this exact structure:

```
## [Content Title — H1]
[Client URL]

### Content Recommendations

**Page Name/Topic:**
[Full title]

**Target Keywords:**
Target KWs — suggested keywords that should appear throughout the content.

- **Primary Keyword:** [keyword]
- **Secondary Keywords:**
  - [keyword 1]
  - [keyword 2]
  - [keyword 3]
  - [keyword 4]

**Current Ranking URLs / Competitor URLs:**
- [URL 1] — [word count]
- [URL 2] — [word count]
- [URL 3] — [word count]

**Word Count:** ~[target] words

**Purpose:**
[1-2 sentences describing the strategic objective of the content]

**Target Audience:**
- [Role 1]
- [Role 2]
- [Role 3]
- [Role 4]

**Where will the content be posted?:** [Blog / Product Page / Landing Page / etc.]

**New or Existing Content:** [New / Update to existing]

---

### SEO & Meta Data Recommendations

**Existing Page Title:** [N/A or current]
**New Page Title:** [optimized title, under 60 chars]

**Existing Meta Description:** [N/A or current]
**New Meta Description:** [optimized description, under 160 chars]

**URL Structure:** /[slug]

**Image & Alt Texts:** [guidance on images needed + alt text approach]

---

### Topics To Include

**H1: [Main title]**

**TL;DR:**
- [Key point 1]
- [Key point 2]
- [Key point 3]
- [Key point 4]
- [Key point 5]

**H2: [Section title]**
- [Subtopic / talking point]
- [Subtopic / talking point]
- [Subtopic / talking point]

**H2: [Section title]**
- [Subtopic / talking point]

[Continue with full H2/H3 outline structure covering all major sections]

**H2: Frequently Asked Questions**
- [Question 1]?
  [Brief answer direction]
- [Question 2]?
  [Brief answer direction]
[3-5 FAQs total]

---

### Page(s) to Link Within the Content
- [Internal URL 1]
- [Internal URL 2]
- [Internal URL 3]

---

### Notes / Additional Recommendations

**Copy:**
[Any notes on flow, emphasis, or special considerations]

**Optimizing for AIO & LLMs:**
- Conversational Content: Add conversational queries as headings, write direct answers below each
- Structure & Formatting: Single clear H1, H2s for key topics, H3s for supporting info
- Writing Style: Avoid vague/poetic language, use short direct sentences, repeat key phrases consistently
- Summary Enhancements: TL;DR at top, abstracted intro, clear takeaways at end
```

### If Mode A (brief provided):

Read and internalize the provided brief. Summarize the key strategic elements back to the user:
- Title and angle
- Primary keyword and SEO target
- Audience
- Content structure (H2 count, word count target)
- Any notable requirements or constraints

### Stage 1 Output — Present and Collect Feedback

Display the brief (generated or summarized) and ask:

> **Brief ready for review.**
>
> Before I move to drafting, please review:
> 1. Is the angle/positioning correct?
> 2. Any H2 sections to add, remove, or reorder?
> 3. Any keyword adjustments?
> 4. Anything else to change?
>
> Reply with feedback or "approved" to proceed to Stage 2.

**Do NOT proceed to Stage 2 until the user approves or provides feedback.** If feedback is given, revise the brief and present again.

---

## Stage 2: Copy Agent

**Role:** Expert copywriter channeling the brand voice. Takes the approved brief and produces draft copy.

### Instructions for the Copy Agent:

1. **Write with the style guide loaded, and enforce it as you draft, not after.** The Copy Agent must produce clean copy that already passes the style guide. Stage 3 is for final polish and edge cases, not for catching obvious violations. Check each paragraph as you write against:
   - Tone spectrum: match the format type from the style guide
   - Sentence rhythm: short/medium mix, max 25 words, fragments okay for impact
   - Word bank: use approved power words, avoid banned words
   - Emotional levers: follow the priority order defined in the style guide
   - AI patterns watchlist: actively avoid all flagged patterns while drafting (em dashes, flabby colons, deny/affirm, emphasis anxiety, verbose gerund openings, telegraphed pivots, repetitive templating, hyperbole)
   - Phrases to cut: no throat-clearing openers, no meta-commentary, no hedging, no overly formal filler, no restating what was just said
   - Benefit statements: active voice, "you"-focused, never passive/impersonal

2. **Generate 1 draft** that best fits the brief's strategic direction. Briefly state the chosen angle at the top (e.g., "Angle: Problem-first narrative, leads with the pain point before introducing the solution").

   The draft should be a complete piece matching the brief's H2 structure, word count target, and keyword requirements.

3. **Include:**
   - Full body copy with all H1/H2/H3 headings
   - TL;DR section
   - FAQ section with concise answers
   - Meta title and description
   - Internal link placements (naturally woven in)
   - CTA placements

4. **Formatting rules:**
   - Use markdown formatting (headings, bullets, bold)
   - Mark internal link placements with the actual URLs from the brief
   - Mark suggested image placements with `[IMAGE: description + alt text suggestion]`

### Stage 2 Output — Present and Collect Feedback

Present the draft with the chosen angle noted.

> **Draft ready for review.**
>
> **Angle:** [1-sentence angle description]
>
> Please review and let me know:
> 1. Any sections that need rework?
> 2. Tone adjustments?
> 3. Anything to add or cut?
>
> Reply with feedback or "approved" to proceed to Stage 3.

**Do NOT proceed to Stage 3 until the user selects and provides feedback.**

---

## Stage 3: Polish Agent

**Role:** Editor and quality gate. Takes the selected draft + feedback and produces publication-ready copy.

### Instructions for the Polish Agent:

1. **Apply all user feedback** from Stage 2 first.

2. **Run the full style guide checklist** (pulled from the Notion style guide during Setup):

   **All Content checks:**
   - [ ] Tone matches the spectrum position for this content type
   - [ ] Sentences average under 20 words, none over 25
   - [ ] No banned words or phrases (per word bank)
   - [ ] Active voice throughout, benefit statements lead with what the product/feature does
   - [ ] CTAs use approved patterns from the style guide
   - [ ] Emotional levers present in correct priority order

   **Blog Post checks (if applicable):**
   - [ ] H1 matches brief title
   - [ ] TL;DR present at top
   - [ ] H2 structure matches brief outline
   - [ ] FAQs included with concise answers
   - [ ] Internal links placed naturally (not forced)
   - [ ] Word count within 10% of target
   - [ ] All target keywords present at natural frequency

   **AI Pattern checks:**
   - [ ] Zero em dashes in the entire piece (hard ban)
   - [ ] No "landscape/navigate/realm" filler
   - [ ] No "In today's..." openers
   - [ ] No triple-adjective stacking
   - [ ] No "It's important to note that..." hedging
   - [ ] No "This is where [Brand] comes in" transitions
   - [ ] No generic superlatives without proof
   - [ ] No mirrored paragraph structures (same open/close pattern)
   - [ ] No over-attribution ("[Brand] believes/understands/knows")
   - [ ] No deny/affirm constructions
   - [ ] No flabby colon constructions
   - [ ] No verbose gerund openings
   - [ ] No telegraphed pivots

3. **Produce the final output** with:
   - Complete, publication-ready copy
   - A compliance scorecard showing pass/flag on each checklist item
   - Any notes on items that were intentionally kept (with reasoning)

### Stage 3 Output — Present for Final Approval

> **Publication-ready draft complete.**
>
> **Compliance Score:** [X/Y checks passed]
> [Scorecard table]
>
> **Word Count:** [actual] (target: [target])
> **Primary Keyword Density:** [count] uses
>
> Please review the final copy. Reply with:
> - "Approved" — I'll export as .docx
> - Feedback — I'll revise and re-polish

---

## Export Phase

Once the user approves the final copy:

1. **Generate a .docx file** using Node.js with the `docx` package:
   - Proper heading styles (H1, H2, H3)
   - Body text with appropriate spacing
   - Bulleted lists
   - Bold/italic formatting preserved
   - Hyperlinks for internal links
   - Meta block at the end (title, description, URL, keywords)
   - Save to `~/Downloads/[slugified-title]-draft.docx`

2. **Save a generation record** as a local markdown file:
   - Save to `[working-directory]/generation-records/[date]-[slug].md`
   - Include:
     - Brief (final approved version)
     - Stage 1 feedback
     - Stage 2 draft (summarized)
     - Stage 2 feedback
     - Stage 3 feedback
     - Final compliance scorecard
     - Export path

3. **Notify the user:**
   > Final copy exported to `~/Downloads/[filename].docx`
   > Generation record saved to `[working-directory]/generation-records/[filename].md`

---

## Important Rules

- **Never skip a feedback loop.** Each stage must pause for user input before proceeding.
- **Never hallucinate product specs.** If the content involves products, verify against the product deep-dives page. If a spec isn't in the knowledge base, flag it and ask.
- **Stay in voice.** The style guide is the authority. When in doubt, check the reference posts for calibration.
- **Keyword discipline.** Primary keyword should appear in H1, first paragraph, at least 2 H2s, and naturally throughout. Secondary keywords distributed across sections. Never keyword-stuff.
- **Word count is a target, not a prison.** Aim within 10% of the brief's target. Quality over padding.
- **Internal links must be contextually relevant.** Don't force a link where it doesn't fit. Note any brief-specified links that couldn't be placed naturally.
