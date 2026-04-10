# Content Pipeline Configuration

This skill requires a Notion knowledge base and Claude Code with Notion MCP tools. Follow the steps below to configure it for a new client.

---

## Prerequisites

1. **Claude Code** installed ([claude.ai/code](https://claude.ai/code))
2. **Notion MCP integration** connected in Claude Code settings
   - The Notion integration must have access to the workspace pages you'll reference
3. **Node.js** installed (for .docx export via the `docx` package)

---

## Step 1: Build the Notion Knowledge Base

Create the following 4 pages in your Notion workspace. These can live anywhere (standalone pages, inside a database, etc.), but you'll need their page IDs.

### 1. Tone & Style Guide

This is the most important page. It should contain:

| Section | What to include |
|---|---|
| **Brand Voice** | 3-5 voice traits with "This, Not That" examples |
| **Tone Spectrum** | How tone shifts by content type (blog, product page, landing page, etc.) |
| **Sentence & Rhythm Patterns** | Paragraph length rules, sentence length range, opening sentence patterns, phrases to cut |
| **Person/POV & Pronouns** | Default pronouns (we/you), active voice rules, benefit statement patterns |
| **Word Bank** | Preferred vocabulary by category + words/phrases to avoid with alternatives |
| **Emotional Levers** | Ranked list of emotional appeals the brand uses (e.g., trust first, then value) |
| **CTA Patterns** | CTA hierarchy with approved phrasing for each priority level |
| **Formatting Conventions** | Headline style, bold usage, exclamation point rules, technical term handling |
| **Page-Type Templates** | Formula/structure for each content type (product page, blog post, FAQ, etc.) |
| **Writing Checklist** | Per-content-type checklists for quality review |
| **AI Writing Patterns** | Patterns to watch for/avoid in AI-drafted content with examples |

> **Tip:** If you're starting from scratch, scrape 5-10 pages from the client's website and 5-10 blog posts. Analyze them for voice, tone, rhythm, and vocabulary patterns. Build the style guide from that analysis.

### 2. Reference Library

A page containing 5-10 representative content pieces (blog posts, web pages, etc.) that exemplify the brand voice. These serve as calibration examples for the Copy Agent.

### 3. Product/Service Deep-Dives (optional)

Detailed specs, features, certifications, and messaging for the client's products or services. Only needed if the content pipeline will reference specific offerings.

### 4. Content Tracker (optional)

A mirror of whatever content workflow tool the team uses (Google Sheets, Asana, etc.). Helps the pipeline understand what's in queue, in progress, or published.

---

## Step 2: Get Notion Page IDs

For each page you created, grab the page ID:

1. Open the page in Notion
2. Click "Share" > "Copy link"
3. The URL looks like: `https://www.notion.so/Your-Page-Title-abc123def456`
4. The page ID is the last part: `abc123def456` (with or without dashes)

---

## Step 3: Update the SKILL.md

Open `SKILL.md` and replace the placeholder IDs in the **Setup Phase** section:

```
YOUR_STYLE_GUIDE_PAGE_ID        → your actual style guide page ID
YOUR_REFERENCE_LIBRARY_PAGE_ID  → your actual reference library page ID
YOUR_PRODUCT_DEEP_DIVES_PAGE_ID → your actual product deep-dives page ID
YOUR_CONTENT_TRACKER_PAGE_ID    → your actual content tracker page ID
```

If you're not using the optional pages (deep-dives, tracker), remove those steps from the Setup Phase entirely.

---

## Step 4: Install the Skill

Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/content-pipeline

# Copy the skill file
cp SKILL.md ~/.claude/skills/content-pipeline/SKILL.md
```

---

## Step 5: Create the Generation Records Directory

```bash
mkdir -p ~/[your-working-directory]/generation-records
```

Update the path in SKILL.md (Export Phase, step 2) to match your working directory.

---

## Step 6: Install the docx Package

The export phase uses Node.js to generate .docx files:

```bash
cd /tmp && npm install docx
```

---

## Step 7: Test

1. Open Claude Code in your working directory
2. Type `/content-pipeline`
3. The skill should load, fetch your Notion pages, and confirm "Brand guidelines loaded"
4. Try Mode B: give it a topic and let it generate a brief

---

## Customization Notes

### Adapting the AI Pattern Checks

The default AI pattern checklist includes:
- Em dashes (hard ban)
- Flabby colon constructions
- Deny/affirm patterns
- Emphasis anxiety
- Verbose gerund openings
- Telegraphed pivots
- Repetitive structural templating
- Hyperbole and inflated language

You may want to adjust these based on the client's existing voice. For example, if the client's natural writing style uses em dashes, remove the hard ban and set a frequency limit instead.

### Adapting the Brief Template

The brief template is designed for SEO-focused blog content. If your team primarily produces other content types (email, social, landing pages), modify the template structure in Stage 1 to match your workflow.

### Adding More Stages

The pipeline is designed to be extended. Common additions:
- **Stage 0: Research Agent** — pulls competitor content, keyword data, and SERP analysis before brief generation
- **Stage 4: Expert Panel** — scores the final copy against a multi-expert rubric (see the `content-ops` skill for an example)
