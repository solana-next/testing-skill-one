---
name: testing-skill-one
description: A dedicated testing skill for pipeline validation and infrastructure checks. Use when verifying skill loading, triggering behavior, or end-to-end packaging workflows. Trigger on phrases like "testing skill one", "skill one test", "run skill one", or any request to validate the skill system.
---

# Testing Skill One

A minimal skill for testing purposes only. No production use.

## Purpose

- Verify skill load and trigger mechanics
- Validate packaging and publishing pipelines
- Serve as a numbered test fixture (skill one of a possible series)

## Behavior

When triggered, Claude should:

1. Confirm that **Testing Skill One** has loaded successfully
2. Echo back any user-provided input
3. Report the test as passed

## Quick Start

**Prompt:** "Run testing skill one"  
**Expected response:** Confirmation of load + input echo + pass report

## Notes

- Part of a potential numbered test series (skill one, skill two, etc.)
- Safe to trigger repeatedly — no side effects
- Do not use in production workflows
