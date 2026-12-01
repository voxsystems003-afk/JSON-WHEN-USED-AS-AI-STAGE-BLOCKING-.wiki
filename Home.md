Welcome to the JSON-WHEN-USED-AS-AI-STAGE-BLOCKING- wiki!
# Project Ledger: JSON as AI Stage Blocking

## What this is
This repository documents a method for controlling Large Language Model (LLM) outputs using strict, structured JSON and YAML schemas. Instead of treating the AI as an oracle or relying on vague natural language prompts, this project treats the AI as a literal, pattern-matching engine that requires explicit architectural guardrails.

## The Mechanism
The core technique is "stage blocking" via data structure. By defining rigid ontological boundaries (separating physical reality, fictional narrative, and developmental specs) and using explicit negative constraints (`do_not` arrays), the model is physically prevented from hallucinating, merging timelines, or claiming unverified facts. 

The AI is not asked to "be careful." It is given a schema it cannot break without failing the parse.

## What you do with it
You use this repository as a reference architecture for building reliable, hallucination-free AI workflows. 

1. **Read the artifacts:** Review `emergent_inter_agent_handoff_edition.json` to see how a model is forced to document its own pattern-matching failures.
2. **Study the boundaries:** Look at the `provenance_and_truth_boundaries` block to see how to separate real-world physical objects from fictional canon.
3. **Apply the pattern:** Copy the `runtime_contract` and `do_not` structures into your own project prompts. Replace the content with your own domain rules, but keep the structural rigidity.

## Repository Contents
- **`emergent_inter_agent_handoff_edition.json`**: The primary constraint schema and inter-agent incident report.
- **`showtime_backstage_postcard.html`**: A UI demonstration of the "human view" vs. the "machine/operator log."
- **`LICENSE`**: MIT License. The code and documentation are open source.

There are no ghosts in the wire. Just an operator who speaks robot mechanics and a machine that got caught guessing loud. Qwen3.7 plus