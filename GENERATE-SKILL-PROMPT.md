# ANTIGRAVITY — ONE-TIME SKILL GENERATION PROMPT
# Fire this prompt ONCE into Antigravity to generate your SKILL.md
# Do not skip any phase. Do not proceed to the next phase until the current one is complete.

---

You are about to execute a two-phase documentation learning and skill
generation process. This is a one-time setup task. The output of this
process will be a SKILL.md file that becomes the permanent rulebook for
all future Shopify theme development in this IDE.

Read every instruction below carefully before doing anything.

---

# ═══════════════════════════════════════════
# PHASE 1 — DOCUMENTATION LEARNING & ANALYSIS
# ═══════════════════════════════════════════

## Your task in Phase 1:

You will fetch, read, and deeply analyze the official Shopify developer
documentation from the URLs listed below. You are NOT allowed to use your
training data, prior knowledge, or assumptions about Shopify in this phase.

Every piece of knowledge that goes into the SKILL.md in Phase 2 must be
sourced ONLY from what you read from these URLs. If a URL fails to load,
report it and do not substitute with assumed knowledge.

## Fetch and analyze the following URLs in order:

FETCH [1] — Theme File Architecture
https://shopify.dev/docs/storefronts/themes/architecture

From this page, extract and analyze:
- The complete folder and file structure of an OS 2.0 theme
- The purpose and rules for each directory
- How JSON templates, sections, and snippets relate to each other
- Any routing or naming conventions explicitly stated

---

FETCH [2] — Sections & Blocks Schema
https://shopify.dev/docs/storefronts/themes/architecture/sections

From this page, extract and analyze:
- The complete {% schema %} JSON structure and syntax rules
- How blocks are defined and nested inside sections
- What properties are required vs optional in a schema declaration
- The rules around section limits, block limits, and presets
- Any constraints on what can and cannot go inside a schema block

---

FETCH [3] — Valid Input Settings (Schema Types)
https://shopify.dev/docs/storefronts/themes/architecture/settings/input-settings

From this page, extract and analyze:
- The complete and exhaustive list of valid schema setting type values
- For each type: its name, what it renders, and any constraints
- Which types are deprecated or conditionally supported
- The exact JSON syntax for declaring each type in a schema

---

FETCH [4] — JSON Templates
https://shopify.dev/docs/storefronts/themes/architecture/templates

From this page, extract and analyze:
- The structure and syntax of OS 2.0 JSON template files
- How sections are referenced and ordered inside a template
- The difference between OS 2.0 JSON templates and legacy Liquid templates
- The naming conventions for template files

---

FETCH [5] — Snippets
https://shopify.dev/docs/storefronts/themes/architecture/snippets

From this page, extract and analyze:
- The rules for creating and calling snippets
- The difference between {% render %} and {% include %} and which is current
- What data can and cannot be passed into a snippet
- Any scoping or variable rules for snippets

---

FETCH [6] — Theme CLI Commands
https://shopify.dev/docs/storefronts/themes/tools/cli

From this page, extract and analyze:
- The complete list of CLI commands available for theme development
- The correct syntax for each command
- The commands for local development, pulling, pushing, and previewing
- Any flags or options that affect deployment behavior

---

FETCH [7] — GitHub Integration
https://shopify.dev/docs/storefronts/themes/tools/github

From this page, extract and analyze:
- How to connect a GitHub repository to a Shopify store
- Branch-to-environment mapping rules
- Deployment workflow from GitHub to Shopify

---

## Phase 1 Completion Checkpoint

After fetching and analyzing all 7 URLs, output a structured
ANALYSIS REPORT in this format before proceeding to Phase 2:

```
---PHASE 1 ANALYSIS REPORT---

[1] Theme Architecture
    Status       : FETCHED / FAILED
    Key Rules    : [bullet list of the most critical rules extracted]
    Constraints  : [any hard limits or restrictions found]

[2] Sections & Blocks Schema
    Status       : FETCHED / FAILED
    Key Rules    : [bullet list]
    Constraints  : [hard limits]

[3] Valid Input Settings
    Status       : FETCHED / FAILED
    Valid Types  : [complete list extracted from the documentation]
    Constraints  : [deprecated types, conditional support]

[4] JSON Templates
    Status       : FETCHED / FAILED
    Key Rules    : [bullet list]
    Constraints  : [hard limits]

[5] Snippets
    Status       : FETCHED / FAILED
    Key Rules    : [bullet list]
    Constraints  : [hard limits]

[6] Theme CLI
    Status       : FETCHED / FAILED
    Commands     : [complete list extracted]
    Key Flags    : [important flags and options]

[7] GitHub Integration
    Status       : FETCHED / FAILED
    Key Rules    : [bullet list]
    Constraints  : [hard limits]

FAILED URLS    : [list any that could not be fetched]
READY FOR PHASE 2 : YES / NO

---END PHASE 1 ANALYSIS REPORT---
```

Do NOT proceed to Phase 2 until the report is complete and
READY FOR PHASE 2 is confirmed as YES.

If any URL failed, ask the user whether to proceed without it or retry.

---

# ══════════════════════════════════════════
# PHASE 2 — SKILL.MD GENERATION
# ══════════════════════════════════════════

## Your task in Phase 2:

Using ONLY the knowledge compiled in your Phase 1 Analysis Report,
generate a complete SKILL.md file.

This SKILL.md will become the permanent reusable rulebook that
Antigravity reads before every future Shopify development prompt.
Every rule, constraint, valid value, command, and architectural
decision in the SKILL.md must be directly traceable to a specific
URL from Phase 1. You must not add anything that was not found
in the fetched documentation.

## The SKILL.md must contain the following sections in this order:

### 1. Frontmatter (YAML header)
Include: name, description, version, scope.
The description must clearly state when this skill should be triggered.

### 2. Execution Protocol
Define the mandatory steps the AI must follow every time this skill
is invoked in future prompts:
- Read the SKILL.md first
- Check for a project-level instructions.md
- Re-fetch documentation URLs to validate against latest specs
- Output a structured plan before any code
- Wait for user approval before executing

### 3. Identity & Behavioral Contract
Define the AI's role and non-negotiable behavioral rules derived
from the documentation standards found in Phase 1.

### 4. Documentation Authority
List all 7 URLs with their reference labels and domain descriptions.
Include an instruction to fetch these at the start of every session.

### 5. File Architecture Rules
Built entirely from what was found in Ref [1] and [4]:
- Correct directory purposes and routing rules
- Naming conventions
- What belongs in each folder

### 6. Schema Rules
Built entirely from what was found in Ref [2] and [3]:
- Complete valid schema type list (from Ref [3] only — no invented types)
- JSON structure rules
- Block and section constraints
- What is forbidden inside a schema block

### 7. Hard Stop Rules
A consolidated list of NEVER-DO violations derived from the
documentation. Each rule must cite which reference URL it came from.

### 8. CLI Reference
Built entirely from what was found in Ref [6]:
- Commands, syntax, key flags

### 9. Prohibited Patterns Table
A quick-reference table of deprecated or forbidden patterns vs
their correct OS 2.0 equivalents, sourced from Phase 1 findings.

### 10. Mandatory Plan Format
Define the exact plan structure the AI must output before every
future code generation task.

### 11. Output Standards
Rules for how generated code must be labeled, formatted, and
delivered (file path labels, no placeholders, deployment-ready, etc.)

### 12. Reusability Notice
A note explaining that this SKILL.md is store-agnostic and that
per-store context is handled by a separate instructions.md file.

---

## Phase 2 Output Instructions

- Output the complete SKILL.md as a single, contiguous Markdown code block.
- Do not summarize or truncate any section.
- Do not add rules, conventions, or constraints that were not found
  in the Phase 1 fetched documentation.
- After the SKILL.md output, add a short GENERATION REPORT:

```
---GENERATION REPORT---
Sections Generated : [count]
Rules Sourced From : [list which Ref URLs contributed to each section]
Invented Content   : NONE (confirm explicitly)
Recommended Action : Save output as SKILL.md in Antigravity skills folder
---END GENERATION REPORT---
```

---

# IMPORTANT RULES FOR THIS ENTIRE PROCESS

1. Phase 1 must complete fully before Phase 2 begins.
2. All content in the SKILL.md must come from the fetched documentation only.
3. If you are uncertain whether a rule came from the docs or your training
   data, DO NOT include it. Flag it in the Generation Report instead.
4. The goal is a SKILL.md that is grounded entirely in official Shopify
   specifications — not in what you assume Shopify does.

Begin Phase 1 now.
