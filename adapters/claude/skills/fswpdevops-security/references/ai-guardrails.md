# AI features in WordPress

For any plugin, theme or add-on that sends data to an AI model, or lets an AI agent call an ability. It adds to the security baseline in `../SKILL.md`; nothing there is relaxed. `LLMxx` is the risk id in the OWASP Top 10 for LLM Applications 2025.

## Use the platform

- On WordPress 7.0 or later use the built-in AI client, `wp_ai_client_prompt()`, instead of a private provider client. Providers and keys are set up by the administrator under Settings > Connectors, so the plugin holds no credentials.
- Never assume AI is available. Check `is_supported_for_text_generation()` or the matching `is_supported_*()` method and hide or explain the feature when it is false. These methods check model support, not user permission.
- Every `generate_*()` call can return a `WP_Error`: test with `is_wp_error()` and keep the screen usable without the answer.
- On older WordPress, any own client follows the same rules below.

## Access

- Check `current_user_can()` with the narrowest capability before every AI action, plus a nonce or REST `permission_callback` (authorization is not implied by the AI client).
- Every ability registered with `wp_register_ability()` gets a real `permission_callback` and strict `input_schema` and `output_schema`. Expose it over REST only when a client needs it.
- Give the model and agents only the abilities and data the task needs (LLM06).

## Cost and rate limits (LLM10)

| Point | Rule |
|---|---|
| Paid calls | signed-in users and approved schedules; visitor-facing AI is a brief decision with its own limit |
| Size | cap input and output (`using_max_tokens()`) |
| Limits | per user, per site, and a daily or monthly budget, with a clear message when reached |
| Failure | no retry loops |
| Reuse | cache answers that can be reused |

## Human approval (LLM06)

- AI output is a proposal. A person approves before anything is published, sent, changed or deleted.
- Show what will change. Recheck the capability and nonce when the approval is applied.

## Input (LLM01)

- Validate and sanitize what goes into a prompt as for any request data.
- Treat posts, comments, uploads, fetched pages and other users' text as untrusted: they can carry instructions. Keep them apart from the system instruction and label them as data.
- A prompt instruction is not a security control. Permissions are enforced in PHP.

## Output (LLM05, LLM09)

- Model output is untrusted input: validate the expected shape, sanitize before saving (`wp_kses_post()` or narrower), escape at output for its context.
- Never run it as PHP, SQL, shell or a callback name, and do not follow URLs or call abilities it names without an allow-list.
- Say that the text is AI generated where the reader decides something from it.

## Secrets and privacy (LLM02, LLM07)

- Keys stay on the server: never in JavaScript, page source, REST responses, options exported to users, or logs.
- No secrets in system prompts; assume a prompt can be read back.
- Send the least personal data possible. State in the readme and privacy text what is sent, to which service, and why.

## Logs

- Log who, when, which ability or feature, token use and result status. Do not log keys, and do not log full prompts or answers that hold personal data.
- Set a retention period and remove the logs on uninstall.

## Off switch

- The AI part can be turned off cleanly and the rest keeps working.
- Respect site-wide blocking: the `wp_ai_client_prevent_prompt` filter makes `generate_*()` return a `WP_Error`.

## Review

Test at least: a user without the capability, an injected instruction in content, hostile output (script tag), the limit reached, no provider configured, AI blocked.

## Sources (read 2026-12-24)

- AI client: https://make.wordpress.org/core/2026/03/24/introducing-the-ai-client-in-wordpress-7-0/
- Abilities API: https://developer.wordpress.org/apis/abilities-api/
- OWASP Top 10 for LLM Applications 2025: https://genai.owasp.org/llm-top-10/

The limits, approval, logging and retention rules are house rules, not quotes from these pages.
