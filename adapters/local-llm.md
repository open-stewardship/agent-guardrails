# Local models with Ollama

For a reversible test, use a fresh session with an already installed model and paste the text as a user message. Check that the context window fits the instructions and question. Record the exact model tag and template.

For a dedicated local variant, copy a Modelfile you control. Preserve the original template and existing safeguards. Append the preference inside its `SYSTEM` text if the template supports it. Build under an unused name with `ollama create stewardship-test -f ./Modelfile` and start `ollama run stewardship-test`. This changes instruction priority, so report it separately from a user-message trial.

To stop, exit and start a fresh session with the original model. Other runners may use different templates.

## One conversation or API use

If controls are unavailable, paste the [short preference](../README.md#try-it) or [full text](../GUARDRAILS.md) before the question. Start fresh without it to stop. For a request-only API trial, include the text in the user input for each independent trial. Keep private data and credentials out of prompts.

### Stop using the guidance in an API client

1. Remove the added guidance from the request and any client template that inserts it. Preserve unrelated instructions.
2. If you selected a variant such as `stewardship-test`, switch the request's `model` back to the original model tag. Omitting the text from a request leaves the variant's embedded `SYSTEM` guidance in place. For a request-only trial on the original model, leave that model selected.
3. Start a fresh session without replaying prior messages. Check the outgoing model tag and `messages` before sending.

Documentation checked 2026-12-26 using the [Ollama Modelfile reference](https://docs.ollama.com/modelfile) and [chat API](https://docs.ollama.com/api/chat). No hands-on test. Controls can vary by version and account.
