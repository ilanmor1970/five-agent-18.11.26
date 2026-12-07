# Project instructions

## LLM Council: default for decisions

Whenever the user brings a decision, a choice between options, an idea to evaluate,
or asks "what should I do / which is better / is this right", run the `llm-council`
skill on it automatically. Do not wait for "council this" and do not ask first.

- Applies to the user's own decisions (business, product, content, pricing, strategy,
  hiring, tooling choices, plans), in any language, including Hebrew
  (e.g. "מה עדיף", "כדאי לי", "מה לעשות", "להחליט", "לבחור").
- Does not apply to: factual questions, direct tasks with no choice to make
  (write/translate/summarize/fix), or Claude's own small implementation choices
  while doing a task.
- Present the verdict in the user's language (Hebrew when they write in Hebrew).
- If the user says "בלי מועצה" / "no council" for a question, answer directly.
