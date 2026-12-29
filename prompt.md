# The prompt given to Claude Code

The notebook `is-it-urgent.ipynb` was written with Claude Code (model: Claude Opus 5.6). The lecturer approved using either Codex or Claude Code.

Before this prompt, Claude Code had already read, in the same conversation, the homework PDF, the 16 `train` messages, the handbook, and the lecturer's class notebooks (`1-upload-examples.ipynb` and `2-first-experiment.ipynb`).

## Implementation prompt (verbatim)

```text
Create a single Google Colab notebook named is-it-urgent.ipynb inside our GitHub repository folder.
Follow the lecturer's homework instructions strictly and use the two class notebooks as references.
The notebook must include:

1. Package installation and loading OPENAI_API_KEY and LANGSMITH_API_KEY from Colab Secrets.
2. Loading the original messages.csv and genesis_prompt.txt from:
https://raw.githubusercontent.com/stavfadida/is-it-urgent/main/
3. Both plain Python evaluators: urgency_match and not_too_late.
4. Testing both evaluators on the four cases specified in the homework, before performing LangSmith operations.
5. Creating the LangSmith dataset maple-court-messages with all 24 examples and their original splits. If it already exists, verify that its contents and splits match the original data before reusing it.
6. Building the always-now agent without any LLM calls.
7. Building the genesis agent using openai:gpt-6-luna, structured output containing urgency and reply, and exactly one model call per message.
8. Running always-now first and genesis second, using both evaluators and only the 16 train examples.
9. Reporting both scores for both experiments.
10. Printing every genesis mistake, including the original message, the agent's urgency, Ruth's urgency, and whether the decision was too early or too late.

Requirements:

* Keep genesis_prompt.txt unchanged.
* Never run experiments on or analyze the holdout examples.
* Verify the expected always-now scores of 7/16 and 16/16.
* Verify that both experiments contain 16 runs and that the mistake count matches the number of incorrect genesis predictions.
* Use clear Markdown section headings so we can run and review the notebook step by step.
* Do not expose API keys.
* Do not add optional features or bonus experiments.

Replace the draft prompt.md with an accurate record of the actual implementation prompt sent to Claude Code, including this message verbatim.
For now, only create the notebook and update prompt.md locally. Do not execute the notebook, run experiments, commit, or push.
Summarize the notebook sections and wait for my approval.
```
