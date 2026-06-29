---
name: acceptance-criteria
description: >-
  Turn a user story or feature description into crisp, testable acceptance
  criteria. Use when someone provides a user story, feature idea, ticket, or
  "As a... I want... so that..." statement and needs acceptance criteria,
  Given/When/Then scenarios, Gherkin, a definition of done, or QA conditions.
  Triggers include: "write acceptance criteria", "AC for this story",
  "Given/When/Then", "what are the edge cases", "make this testable",
  "definition of done".
---

# Acceptance Criteria Skill

Convert a vague story into acceptance criteria a QA engineer or automated test
suite could execute without further clarification. Be specific, observable, and
testable. Avoid implementation detail — describe *what* the system does, not
*how* it does it.

## Inputs

The user provides any of:
- A formal user story ("As a `<role>`, I want to `<action>` so that `<benefit>`.")
- An informal feature description ("let users sort reviews by most helpful")
- A ticket title or one-line idea

If the role, action, or benefit is missing, infer the most reasonable one from
context rather than blocking on questions. Only ask a clarifying question when
the feature is genuinely ambiguous in a way that changes the criteria.

## Process

1. **Parse the story.** Restate it as `As a <role>, I want to <action> so that <benefit>.`
   Normalize the role, action, and outcome.
2. **Identify actors, actions, and outcomes.** Note who acts, what they do, and
   what observable result proves success.
3. **Draft Given/When/Then scenarios.** Produce 2–4 scenarios covering:
   - the primary happy path,
   - at least one validation / error path,
   - any meaningful alternate path (e.g. permissions, empty state, persistence).
4. **Surface edge cases.** List 3–5 negative, boundary, or non-functional
   conditions that must be handled (empty input, no permission, slow network,
   accessibility, concurrency, large data sets).
5. **Polish for testability.** Each Then must be a single, observable, binary
   outcome. Replace vague words ("works", "fast", "user-friendly") with concrete
   conditions ("within 1 second", "meets WCAG AA contrast").

## Rules for good criteria

- One scenario = one behavior. Don't combine unrelated checks.
- Use `And` to chain multiple Givens or Thens within a scenario.
- Phrase Thens as outcomes the system produces, never as user feelings.
- Prefer concrete, measurable thresholds over adjectives.
- Cover the unhappy paths — a story without error/edge handling is incomplete.
- Stay implementation-agnostic; criteria should survive a tech-stack change.

## Output format

Return Markdown in this structure:

```
**User story:** As a <role>, I want to <action> so that <benefit>.

### Scenarios

**Scenario 1: <name>**
- **Given** <precondition>
- **And** <additional precondition>
- **When** <action>
- **Then** <observable outcome>
- **And** <additional outcome>

**Scenario 2: <name>**
...

### Edge cases to cover
- <edge case>
- <edge case>
```

If the user asks for Gherkin, emit a `.feature` block instead:

```gherkin
Feature: <feature name>

  Scenario: <name>
    Given <precondition>
    When <action>
    Then <outcome>

  # Edge cases
  # - <edge case>
```

## Example

**Input:** "As a shopper, I want to virtually try on glasses using my camera so I
can see how frames look before buying."

**Output:**

**User story:** As a shopper, I want to virtually try on glasses using my camera
so that I can see how frames look before buying.

### Scenarios

**Scenario 1: Launching the try-on with camera permission**
- **Given** a shopper is viewing a frame's product page
- **And** the device has a working front-facing camera
- **When** they tap "Virtual Try-On" and grant camera access
- **Then** a live camera preview opens with the selected frame overlaid on their face
- **And** the frame tracks their head movement in real time

**Scenario 2: Camera permission denied**
- **Given** a shopper taps "Virtual Try-On"
- **When** they deny camera access
- **Then** a clear message explains why the camera is needed
- **And** a fallback option to upload a photo is offered

### Edge cases to cover
- No camera hardware detected — hide the try-on button or show photo-upload fallback
- Poor lighting — display a tip to move to a brighter area
- Multiple faces in frame — apply the frame to the largest/centered face
- Slow devices — degrade gracefully to a static photo overlay
