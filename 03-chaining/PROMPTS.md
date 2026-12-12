# PROMPTS.md: Living Prompt Pack

> Module 3 · Prompt Chaining. Re-architect the build with prompt chains; capture the reusable ones here.

## How to use this pack

_Each prompt is a reusable step. Chain them: the output of one becomes the input to the next._

## Prompt chain: Valuation-chain-prompting

### Step 1: Expand: add the two missing screens
```
Build the next phase of this app in a strict sequence:
1. Add a screen "{{screen A}}".
2. Add a screen "{{screen B}}".
3. Navigation: write the logic so {{screen A}} links to {{screen B}}.

Build these in order so {{screen A}} is the anchor for {{screen B}}.
```

### Step 2: Behavior: handle loading, empty and error states
```
Apply the following logic constraints to the Review comparables flow:
- Use skeleton screens for the {{list}} loading state.
- If no data is present, show the empty state: "Please enter LTM adjusted EBITDA (£m) and share of "Technical maintenance (%)".".
- On fetch failure, trigger the error state: "Unfortunately an error happened, please refresh.".

Maintain the same design language throughout and tether all behavior strictly to these rules.
```

### Step 3: Refine: polish one thing on one screen
```
The All screens needs a professional CFI-Sytle (https://corporatefinanceinstitute.com/) polish.
1. Start by listing the 3 biggest gaps in typography and spacing compared to CFI style.
2. Once you've identified those, resize the headers and update the colours and design style to match.

Don't change anything else in the project or touch the underlying logic.
```

## Reusable techniques learned

- _____
- _____

## What broke (and the fix)

_Where a single mega-prompt failed and chaining fixed it._

_____

## Show & Swap read

_What my partner understood from my prompts with no explanation, and what I'll change._

- **What they said each prompt does:** _____
- **What they'd swap to reuse it:** _____
- **What I'll tighten:** _____
